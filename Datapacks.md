# Introduction to datapacks
In vanilla Minecraft , datapacks are used for adding custom content, such as advancements, recipes and biomes to the game. Starting from version 3.1, this system will be used letting players add custom interactions. Datapacks consist mainly of [JSON](https://www.json.org/json-en.html) files. 

# Steps
1. Create a simple datapack from the [Minecraft Wiki](https://minecraft.wiki/w/Data_pack/#Contents).
2. Use "ii" as the namespace
3. Create a folder inside "ii" called "interactions"
4. Put the custom interaction json files into the "interactions" folder

The following is the format of the json file:
```yaml
slot:
  - Specification for slot item.
  - item:
      - The item that should be in the slot for the interaction to occur. Incompatible with tag.
  - tag:
      - The tag that the slot item should match for the interaction to occur. Incompatible with item.
  - consume:
      - The number of items consumed in the interaction. Incompatible with damage, replace.
  - damage:
      - The durability used for the slot item. Incompatible with consume, replace.
  - replace:
      - Item to replace the slot item after Interaction. Incompatible with consume, damage.
cursor:
  - Specification for cursor item.
  - item:
      - The item that should be held in the cursor for the interaction to occur. Incompatible with tag.
  - tag:
      - The tag that the cursor item should match for the interaction to occur. Incompatible with item.
  - consume:
      - The number of the cursor item consumed in the interaction. Incompatible with damage, replace.
  - damage:
      - The durability used for the cursor item. Incompatible with consume, replace.
  - replace:
      - Item to replace the slot item after Interaction. Incompatible with consume, damage.
output:
  - Array of output item stacks.
  - If the slot and cursor stacks end up empty, the outputs replace the slot and cursor stacks.
  - Otherwise, they are given to the player in other slots.
  - Each of the outputs include the following specifications.
  - item:
      - The type of item given to the player after the interaction. 
          - For referencing the slot, use ii:slot. 
          - For referencing the cursor, use ii:cursor.
          - Otherwise, use the identifier of the item
  - damage:
      - Durability dealt to given stack. Rounded up to the nearest integer. Incompatible with count.
  - count:
      - The number of items of the output stack. Incompatible with damage.
```