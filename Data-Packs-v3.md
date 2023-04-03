# Data Packs
For general data pack information you can look [here](https://minecraft.fandom.com/wiki/Data_pack) and [here](https://minecraft.fandom.com/wiki/Tutorials/Creating_a_data_pack).

ActionInventory mod uses data packs to locate what inventories and openers to load.  
Data packs have the following structure:  
<pre>
(data pack name)
  ├ pack.mcmeta
  ├ pack.png
  └ data
    └ (namespace)
      └ actioninventory
        ├ inventories
        | └ (inventory).json
        └ openers
          └ (opener).json
</pre>
The `(data pack name)` and `(namespace)` can be anything you want. The `inventories` folder holds the files for all inventories and the `openers` folder holds the files for all openers.

You have to put the data packs into the `datapacks` folder for each world. If you want data packs to automatically be added to all worlds you can use a mod like [Data Loader](https://modrinth.com/mod/dataloader).

### Example Data Pack
[Example Pack.zip](https://github.com/RealMegaMinds/ActionInventoryMod/files/11138213/Example.Pack.zip)  
(pack_format may need to be changed depending on Minecraft version)