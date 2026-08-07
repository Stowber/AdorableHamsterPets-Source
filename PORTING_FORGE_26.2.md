# Forge 26.2 Port

This branch tracks the work required to port Adorable Hamster Pets 3.7.0 from
Minecraft 1.21.1 to Minecraft 26.2 on Forge 65.1.0.

## Target

- Minecraft 26.2
- Forge 65.1.0
- Java 25
- Client and dedicated server support

## Migration strategy

1. Preserve the working 1.21.1 build as the baseline.
2. Migrate common Java sources from Yarn to Mojang mappings on 1.21.1.
3. Replace the NeoForge platform module with a native Forge 26.2 module.
4. Update vanilla API usage from 1.21.1 to 26.2.
5. Port rendering and GeckoLib integration.
6. Replace loader-specific dependencies that do not provide Forge 26.2 builds.
7. Validate client startup, dedicated server startup, world persistence, and gameplay.

## Known dependency gap

Fzzy Config 0.7.6 publishes Fabric/Quilt and NeoForge artifacts for Minecraft
26.2, but no native Forge 26.2 artifact. The Forge port must replace or isolate
that integration before it can run on the target server.
