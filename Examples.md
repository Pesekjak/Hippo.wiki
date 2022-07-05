## ProtocolLib Packet Listener
Disables attack particles for 1.17 servers.

**Code:**

```js
import:
    java.lang.Override

    net.minecraft.core.particles.ParticleParam

    org.bukkit.plugin.Plugin

    ch.njol.skript.Skript

    com.comphenix.protocol.ProtocolLibrary
    com.comphenix.protocol.PacketType
    com.comphenix.protocol.PacketType$Play$Server as PacketTypePlayServer
    com.comphenix.protocol.events.PacketAdapter
    com.comphenix.protocol.events.PacketEvent
    com.comphenix.protocol.events.ListenerPriority

preimport:
    hippo.classes.ParticleListener

public skript class hippo.classes.ParticleListener extends PacketAdapter:

    public ParticleListener() super(Plugin, ListenerPriority, PacketType...):
        init:
            set {_skript} to Skript.getInstance()
            set {_priority} to ListenerPriority.NORMAL
            set {_typeArray} to new array PacketType[](1)(PacketTypePlayServer.WORLD_PARTICLES)
            super ({_skript}, {_priority}, {_typeArray})

    @Override
    public void onPacketSending(PacketEvent event):
        stop trigger if (arg-1).getPacketType() is not PacketTypePlayServer.WORLD_PARTICLES
        set {_packet} to (arg-1).getPacket()
        set {_particleOptions} to {_packet}.getSpecificModifier(ParticleParam.class).read(0)
        if {_particleOptions}.a() is "minecraft:damage_indicator" or "minecraft:sweep_attack":
            (arg-1).setCancelled(true)

    compile now

on load:
    set {particleListener} to new ParticleListener()
    ProtocolLibrary.getProtocolManager().addPacketListener({particleListener})

on unload:
    ProtocolLibrary.getProtocolManager().removePacketListener({particleListener})
```