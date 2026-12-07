package dev.ghostmode;

import io.papermc.paper.chat.ChatRenderer;
import io.papermc.paper.event.player.AsyncChatEvent;
import net.kyori.adventure.text.Component;
import net.kyori.adventure.text.format.NamedTextColor;
import org.bukkit.Bukkit;
import org.bukkit.GameMode;
import org.bukkit.Location;
import org.bukkit.Particle;
import org.bukkit.World;
import org.bukkit.attribute.Attribute;
import org.bukkit.attribute.AttributeInstance;
import org.bukkit.command.Command;
import org.bukkit.command.CommandExecutor;
import org.bukkit.command.CommandSender;
import org.bukkit.entity.Entity;
import org.bukkit.entity.LivingEntity;
import org.bukkit.entity.Mob;
import org.bukkit.entity.Player;
import org.bukkit.event.EventHandler;
import org.bukkit.event.EventPriority;
import org.bukkit.event.Listener;
import org.bukkit.event.block.Action;
import org.bukkit.event.block.BlockBreakEvent;
import org.bukkit.event.entity.EntityDamageByEntityEvent;
import org.bukkit.event.entity.EntityPickupItemEvent;
import org.bukkit.event.entity.EntityTargetLivingEntityEvent;
import org.bukkit.event.entity.FoodLevelChangeEvent;
import org.bukkit.event.player.PlayerInteractEntityEvent;
import org.bukkit.event.player.PlayerInteractEvent;
import org.bukkit.event.player.PlayerJoinEvent;
import org.bukkit.event.player.PlayerQuitEvent;
import org.bukkit.event.player.PlayerSwapHandItemsEvent;
import org.bukkit.event.player.PlayerToggleSneakEvent;
import org.bukkit.inventory.EquipmentSlot;
import org.bukkit.plugin.java.JavaPlugin;
import org.bukkit.potion.PotionEffect;
import org.bukkit.potion.PotionEffectType;
import org.bukkit.scoreboard.Scoreboard;
import org.bukkit.scoreboard.Team;
import org.bukkit.util.RayTraceResult;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.HashSet;
import java.util.Iterator;
import java.util.Map;
import java.util.Set;
import java.util.UUID;

/**
 * GhostMode - режим призрака.
 *
 * /ghost         - включить/выключить режим призрака
 * /ghost phase   - включить/выключить "фазу" (проход сквозь блоки)
 *
 * В режиме призрака:
 *  - игрок полупрозрачный (невидимость + общая команда с canSeeFriendlyInvisibles)
 *  - летает, неуязвим, не голодает, мобы его не атакуют
 *  - может говорить в чате и ставить блоки, но не может ломать
 *  - ПКМ по мобу - вселение; клавиша F (обмен рук) - выйти из моба
 *  - клавиша F без моба - включить/выключить фазу (проход сквозь блоки)
 *  - в фазе: двойной шифт - выйти из фазы
 */
public final class GhostMode extends JavaPlugin implements Listener, CommandExecutor {

    private static final String TEAM_NAME = "ghostmode_all";
    private static final long DOUBLE_SNEAK_MS = 400;
    private static final long ATTACK_COOLDOWN_MS = 500;

    private static final class GhostState {
        final GameMode mode;
        final boolean allowFlight;

        GhostState(GameMode mode, boolean allowFlight) {
            this.mode = mode;
            this.allowFlight = allowFlight;
        }
    }

    private record Possession(Mob mob, boolean ai, boolean collidable) {}

    private final Set<UUID> ghosts = new HashSet<>();
    private final Set<UUID> phasing = new HashSet<>();
    private final Map<UUID, GhostState> states = new HashMap<>();
    private final Map<UUID, Possession> possessed = new HashMap<>();
    private final Map<UUID, Long> lastSneak = new HashMap<>();
    private final Map<UUID, Long> lastAttack = new HashMap<>();

    private Team team;
    private int tickCounter;

    // ------------------------------------------------------------------ lifecycle

    @Override
    public void onEnable() {
        Scoreboard sb = Bukkit.getScoreboardManager().getMainScoreboard();
        team = sb.getTeam(TEAM_NAME);
        if (team == null) {
            team = sb.registerNewTeam(TEAM_NAME);
        }
        // Невидимые игроки из одной команды видят друг друга полупрозрачными.
        team.setCanSeeFriendlyInvisibles(true);
        team.setAllowFriendlyFire(true);

        for (Player p : Bukkit.getOnlinePlayers()) {
            addToTeam(p);
        }

        Bukkit.getPluginManager().registerEvents(this, this);
        getCommand("ghost").setExecutor(this);
        Bukkit.getScheduler().runTaskTimer(this, this::tick, 1L, 1L);
    }

    @Override
    public void onDisable() {
        for (UUID id : new ArrayList<>(ghosts)) {
            Player p = Bukkit.getPlayer(id);
            if (p != null) {
                disableGhost(p);
            }
        }
        try {
            if (team != null) {
                team.unregister();
            }
        } catch (IllegalStateException ignored) {
            // команда уже удалена
        }
    }

    private void addToTeam(Player p) {
        Scoreboard sb = Bukkit.getScoreboardManager().getMainScoreboard();
        if (sb.getEntryTeam(p.getName()) == null) {
            team.addEntry(p.getName());
        }
    }

    // ------------------------------------------------------------------ command

    @Override
    public boolean onCommand(CommandSender sender, Command cmd, String label, String[] args) {
        if (!(sender instanceof Player p)) {
            sender.sendMessage("Только для игроков.");
            return true;
        }
        UUID id = p.getUniqueId();

        if (args.length > 0 && args[0].equalsIgnoreCase("phase")) {
            if (!ghosts.contains(id)) {
                say(p, "Сначала включите режим призрака: /ghost", NamedTextColor.RED);
                return true;
            }
            togglePhase(p);
            return true;
        }

        if (ghosts.contains(id)) {
            disableGhost(p);
        } else {
            enableGhost(p);
        }
        return true;
    }

    // ------------------------------------------------------------------ ghost on/off

    private void enableGhost(Player p) {
        UUID id = p.getUniqueId();
        states.put(id, new GhostState(p.getGameMode(), p.getAllowFlight()));
        ghosts.add(id);
        addToTeam(p);

        p.setGameMode(GameMode.SURVIVAL); // в выживании можно ставить блоки
        p.setAllowFlight(true);
        p.setFlying(true);
        p.setInvulnerable(true);
        p.setCollidable(false);
        p.addPotionEffect(new PotionEffect(
                PotionEffectType.INVISIBILITY, PotionEffect.INFINITE_DURATION, 0, false, false, false));

        say(p, "Вы призрак. ПКМ по мобу - вселиться, F - фаза (сквозь блоки) / выйти из моба.",
                NamedTextColor.AQUA);
    }

    private void disableGhost(Player p) {
        UUID id = p.getUniqueId();
        unpossess(p);
        boolean wasPhasing = phasing.remove(id);
        ghosts.remove(id);
        GhostState st = states.remove(id);

        p.removePotionEffect(PotionEffectType.INVISIBILITY);
        p.setInvulnerable(false);
        p.setCollidable(true);

        GameMode mode = st != null ? st.mode : GameMode.SURVIVAL;
        p.setGameMode(mode);
        if (mode != GameMode.SPECTATOR) {
            unstick(p);
        }
        if (mode != GameMode.CREATIVE && mode != GameMode.SPECTATOR) {
            p.setFlying(false);
            p.setAllowFlight(st != null && st.allowFlight);
        }
        say(p, "Режим призрака выключен.", NamedTextColor.GRAY);
    }

    // ------------------------------------------------------------------ phase (noclip)

    private void togglePhase(Player p) {
        UUID id = p.getUniqueId();
        if (phasing.remove(id)) {
            p.setGameMode(GameMode.SURVIVAL);
            unstick(p);
            p.setAllowFlight(true);
            p.setFlying(true);
            say(p, "Вы снова материальны.", NamedTextColor.AQUA);
        } else {
            unpossess(p);
            phasing.add(id);
            p.setGameMode(GameMode.SPECTATOR);
            say(p, "Фаза: вы проходите сквозь блоки. Двойной шифт - выйти.", NamedTextColor.AQUA);
        }
    }

    /** Если игрок оказался внутри блоков - поднимаем его в ближайшее свободное место. */
    private void unstick(Player p) {
        Location l = p.getLocation();
        if (isFree(l)) {
            return;
        }
        World w = l.getWorld();
        int maxY = w.getMaxHeight();
        for (int y = l.getBlockY(); y < maxY; y++) {
            Location t = new Location(w, l.getBlockX() + 0.5, y, l.getBlockZ() + 0.5, l.getYaw(), l.getPitch());
            if (isFree(t)) {
                p.teleport(t);
                return;
            }
        }
        p.teleport(w.getHighestBlockAt(l).getLocation().add(0.5, 1, 0.5));
    }

    private boolean isFree(Location l) {
        return l.getBlock().isPassable() && l.clone().add(0, 1, 0).getBlock().isPassable();
    }

    // ------------------------------------------------------------------ possession

    private boolean isPossessed(Mob m) {
        for (Possession ps : possessed.values()) {
            if (ps.mob().equals(m)) {
                return true;
            }
        }
        return false;
    }

    private void possess(Player p, Mob m) {
        possessed.put(p.getUniqueId(), new Possession(m, m.hasAI(), m.isCollidable()));
        m.setAI(false);
        m.setCollidable(false);
        p.setFlying(false);
        p.setAllowFlight(false);
        p.teleport(m.getLocation());
        say(p, "Вы вселились в моба. ЛКМ - атака, F - выйти.", NamedTextColor.GREEN);
    }

    private void unpossess(Player p) {
        Possession ps = possessed.remove(p.getUniqueId());
        if (ps != null) {
            release(p, ps);
            say(p, "Вы покинули моба.", NamedTextColor.GRAY);
        }
    }

    private void release(Player p, Possession ps) {
        Mob m = ps.mob();
        if (m.isValid()) {
            m.setAI(ps.ai());
            m.setCollidable(ps.collidable());
        }
        if (p != null && p.isOnline() && ghosts.contains(p.getUniqueId())) {
            p.setAllowFlight(true);
        }
    }

    private void attack(Player p, LivingEntity target) {
        Possession ps = possessed.get(p.getUniqueId());
        if (ps == null || target.equals(ps.mob()) || target.equals(p)) {
            return;
        }
        long now = System.currentTimeMillis();
        if (now - lastAttack.getOrDefault(p.getUniqueId(), 0L) < ATTACK_COOLDOWN_MS) {
            return;
        }
        lastAttack.put(p.getUniqueId(), now);

        AttributeInstance attr = ps.mob().getAttribute(Attribute.ATTACK_DAMAGE);
        double dmg = attr != null ? attr.getValue() : 2.0;
        ps.mob().swingMainHand();
        target.damage(dmg, ps.mob());
    }

    // ------------------------------------------------------------------ tick

    private void tick() {
        tickCounter++;

        // Моб повторяет позицию и поворот игрока
        Iterator<Map.Entry<UUID, Possession>> it = possessed.entrySet().iterator();
        while (it.hasNext()) {
            Map.Entry<UUID, Possession> en = it.next();
            Player p = Bukkit.getPlayer(en.getKey());
            Possession ps = en.getValue();
            if (p == null || !p.isOnline() || !ps.mob().isValid()) {
                it.remove();
                release(p, ps);
                if (p != null && p.isOnline()) {
                    say(p, "Моб погиб или исчез - вы свободны.", NamedTextColor.GRAY);
                }
                continue;
            }
            ps.mob().teleport(p.getLocation());
        }

        // Туман душ вокруг призрака в фазе (в спектаторе его тела другие не видят)
        if (tickCounter % 5 == 0) {
            for (UUID id : phasing) {
                Player p = Bukkit.getPlayer(id);
                if (p != null) {
                    p.getWorld().spawnParticle(Particle.SOUL, p.getLocation().add(0, 1, 0),
                            4, 0.3, 0.5, 0.3, 0.01);
                }
            }
        }
    }

    // ------------------------------------------------------------------ events

    @EventHandler
    public void onJoin(PlayerJoinEvent e) {
        addToTeam(e.getPlayer());
    }

    @EventHandler
    public void onQuit(PlayerQuitEvent e) {
        Player p = e.getPlayer();
        if (ghosts.contains(p.getUniqueId())) {
            disableGhost(p);
        }
        lastSneak.remove(p.getUniqueId());
        lastAttack.remove(p.getUniqueId());
    }

    /** F: выйти из моба, либо включить/выключить фазу. */
    @EventHandler
    public void onSwap(PlayerSwapHandItemsEvent e) {
        Player p = e.getPlayer();
        if (!ghosts.contains(p.getUniqueId())) {
            return;
        }
        e.setCancelled(true);
        if (possessed.containsKey(p.getUniqueId())) {
            unpossess(p);
        } else {
            togglePhase(p);
        }
    }

    /** Двойной шифт в фазе - выйти из фазы. */
    @EventHandler
    public void onSneak(PlayerToggleSneakEvent e) {
        Player p = e.getPlayer();
        UUID id = p.getUniqueId();
        if (!e.isSneaking() || !phasing.contains(id)) {
            return;
        }
        long now = System.currentTimeMillis();
        long prev = lastSneak.getOrDefault(id, 0L);
        lastSneak.put(id, now);
        if (now - prev < DOUBLE_SNEAK_MS) {
            lastSneak.remove(id);
            togglePhase(p);
        }
    }

    /** ПКМ по мобу - вселение. */
    @EventHandler
    public void onInteractEntity(PlayerInteractEntityEvent e) {
        Player p = e.getPlayer();
        UUID id = p.getUniqueId();
        if (!ghosts.contains(id) || e.getHand() != EquipmentSlot.HAND) {
            return;
        }
        if (possessed.containsKey(id) || phasing.contains(id)) {
            return;
        }
        if (e.getRightClicked() instanceof Mob m && !isPossessed(m)) {
            e.setCancelled(true);
            possess(p, m);
        }
    }

    /** ЛКМ по цели во время вселения - бьёт моб. */
    @EventHandler(priority = EventPriority.HIGH, ignoreCancelled = true)
    public void onDamage(EntityDamageByEntityEvent e) {
        if (e.getDamager() instanceof Player p && possessed.containsKey(p.getUniqueId())) {
            e.setCancelled(true);
            if (e.getEntity() instanceof LivingEntity target) {
                attack(p, target);
            }
        }
    }

    /** ЛКМ по воздуху/блоку во время вселения - атака лучом. */
    @EventHandler
    public void onInteract(PlayerInteractEvent e) {
        Player p = e.getPlayer();
        Possession ps = possessed.get(p.getUniqueId());
        if (ps == null || e.getHand() != EquipmentSlot.HAND) {
            return;
        }
        if (e.getAction() != Action.LEFT_CLICK_AIR && e.getAction() != Action.LEFT_CLICK_BLOCK) {
            return;
        }
        Location eye = p.getEyeLocation();
        RayTraceResult r = p.getWorld().rayTraceEntities(eye, eye.getDirection(), 3.5, 0.2,
                en -> en instanceof LivingEntity && !en.equals(p) && !en.equals(ps.mob()));
        if (r != null && r.getHitEntity() instanceof LivingEntity target) {
            attack(p, target);
        }
    }

    /** Призрак не может ломать блоки. */
    @EventHandler(priority = EventPriority.HIGHEST)
    public void onBlockBreak(BlockBreakEvent e) {
        Player p = e.getPlayer();
        if (ghosts.contains(p.getUniqueId())) {
            e.setCancelled(true);
            p.sendActionBar(Component.text("Призраки не могут ломать блоки", NamedTextColor.GRAY));
        }
    }

    @EventHandler
    public void onFood(FoodLevelChangeEvent e) {
        if (e.getEntity() instanceof Player p && ghosts.contains(p.getUniqueId())) {
            e.setCancelled(true);
        }
    }

    @EventHandler
    public void onTarget(EntityTargetLivingEntityEvent e) {
        if (e.getTarget() instanceof Player p && ghosts.contains(p.getUniqueId())) {
            e.setCancelled(true);
        }
    }

    @EventHandler
    public void onPickup(EntityPickupItemEvent e) {
        if (e.getEntity() instanceof Player p && ghosts.contains(p.getUniqueId())) {
            e.setCancelled(true);
        }
    }

    /** Префикс [Призрак] в чате. Писать в чат призрак может как обычно. */
    @EventHandler
    public void onChat(AsyncChatEvent e) {
        if (!ghosts.contains(e.getPlayer().getUniqueId())) {
            return;
        }
        e.renderer(ChatRenderer.viewerUnaware((source, name, message) ->
                Component.text("[Призрак] ", NamedTextColor.GRAY)
                        .append(name)
                        .append(Component.text(": ", NamedTextColor.GRAY))
                        .append(message)));
    }

    // ------------------------------------------------------------------ util

    private void say(Player p, String text, NamedTextColor color) {
        p.sendMessage(Component.text(text, color));
    }
}
