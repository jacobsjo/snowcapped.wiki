The Snowcapped editor is build based on the layout of the vanilla overworld: Biomes are laid out in a grid of input values. Each grid cell can be individually filled with the biome to generate. To allow an easier editing process of this 6d-grid the grid is split into 3 stages:

From the bottom to the top:
### Biomes
A list of biomes that can be assigned to generate at different places. You can add more (i.e. custom) Biomes by clicking the 
**⊕** button. Custom biomes can be assigned a custom color by clicking the color rectangle next to their name.

### Layouts
Layouts specify a biome based on `humidity` and `temperature` and a binary `"Mode"`. To open a Layout for editing, **right click** it in the left sidebar. Use the **⊕** button to add a new Layout.

The layouts are a grid, each grid cell can be filled with a Biome to be used in that grid cell. Select a Biome for painting by **left clicking** the biome in the sidebar, then **left click** the grid cell to paint it.

Instead of painting a biome, you can also refrence a different Layout by selecting the other layout for painting with **left click**. This will result in the biome used by that layout. If you then update the referenced layout the used biome will update in both layouts. You can **right click** on a reference in the grid to open the referenced layout.

To paint based on the "Mode", hold **Ctrl** while painting, this will only paint one triangle. When using the layout later you will be able to select which mode of the layout you want.

Below is the vanilla "Middle" Layout that is used in normal (flat) areas of the world:

![Layout](https://user-images.githubusercontent.com/10163794/202241080-177f657e-00b3-4726-8d8b-5234899cd6e5.png)


