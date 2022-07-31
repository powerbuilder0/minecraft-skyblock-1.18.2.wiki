example code
```
{
  "sea_level": 32,
  "disable_mob_generation": false,
  "aquifers_enabled": false,
  "ore_veins_enabled": false,
  "legacy_random_source": true,
  "default_block": {
    "Name": "minecraft:stone"
  },
  "default_fluid": {
    "Name": "minecraft:water",
    "Properties": {
      "level": "0"
    }
  },
  "noise": {
    "min_y": 0,
    "height": 256,
    "size_horizontal": 2,
    "size_vertical": 2,
    "sampling": {
      "xz_scale": 1,
      "y_scale": 1,
      "xz_factor": 80,
      "y_factor": 1000
    },
    "bottom_slide": {
      "target": -1,
      "size": 20,
      "offset": -1
    },
    "top_slide": {
      "target": -1,
      "size": 20,
      "offset": -1
    },
    "terrain_shaper": {
      "offset": 0,
      "factor": 0,
      "jaggedness": 1
    }
  },
```

# sea_level 
effects the height water generates when aquifers_enabled is true or false, water generates from Y 0 to the specified height

# disable_mob_generation 
when a new world generates for the first time mobs aren't spawned as the world loads in and only generate after the players start playing the game normally

# aquifers_enabled 
if aquifers_enabled are enabled it overrides sea generation and there will be no sea if the setting is ```true```

# ore_veins_enabled
doesn't appear to make any noticeable difference if its ```true``` or ```false```

# legacy_random_source
black and white, night and day difference in how world generation is affected when ```true``` and ```false```

# default_block default_fluid
default_block is stone in overworld, nether rack in the nether, and end stone in the end. default_fluid is water in overworld, lava in nether, and air in the end.

# min_y and height
min_y is the height at which terrain starts plus the addition of height. eg. min_y = 0 + height 4 = 4, min_y 4 height 4 = 8. its only 4 blocks high that generates but one has nothing underneath and the other has 4 blocks of air before 4 blocks of generated terrain on top.

# size_horizontal and size_vertical
size_horizontal and size_vertical stretch or squash the generation of terrain 

# sampling xz_scale y_scale xz_factor y_factor
its takes samples between xz_scale and y_scale and uses xz_factor and y_factor to divide or multiply the scaling to effect the world generation

# bottom_slide top_slide target size offset
bottom_slide (target size offset) and top_slide (target size offset) effect and what height terrain is cut of above and below, and if its flat or rounded, and the area and size at which it does.

# terrain_shaper offset factor jaggedness
at the time of writing and from my little to none research there was not any useful explanation on what any of these settings do

# noise_router barrier fluid_level_floodedness fluid_level_spread lava
at the time of writing and from my little to none research there was not any useful explanation on what any of these settings do