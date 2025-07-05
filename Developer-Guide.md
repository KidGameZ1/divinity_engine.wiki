# Developer Guide – Divinity Engine
Welcome to the **Divinity Engine** Developer Hub — the official guide for creating Java-based addon mods that extend the divine systems of Divinity Engine.
This documentation is intended for Forge mod developers using Java, not datapacks or scripting APIs.
## Getting Started
To create an addon for Divinity Engine, you'll need:
* Minecraft Forge 1.20.1
* Divinity Engine as a required mod dependency
* Java knowledge & a working mod setup
* Familiarity with Forge registration systems (e.g., DeferredRegister, events)
## Key Concepts
* Gods - Java-registered deities with blessings, curses, and shrine info
* Blessings - Powers granted to the player when favor is high enough
* Curses - Negative effects triggered when favor falls into “Enemy”
* Favor - A numerical system (-100 to +100) tracked per god
* Shrines - Contact points for gods, handled through the custom shrine block
## Creating a New God
1. Create a class that extends BaseGod
2. Define its:
> * Domains
> * Blessings
> * Curse (Optional)
> * Text Color
3. Register just like a Item Registry
## Creating a Blessing
1. Create a class that extends Blessings
## Creating a Curse
1. Create a class that extends Curse
2. Override the its functions
3. Register just like a Item Registry
## Shrine Integration
> * Divinity Engine provides a universal shrine block.
> * It is up to your mod to generate shrines using worldgen or structure templates.
> * Gods must be linked to the shrine block using their registry ID.
To connect a shrine structure:
> * Include the shrine block at its core
> * Ensure it's in the correct dimension
> * Spawn with spacing/separation rules to avoid overlap