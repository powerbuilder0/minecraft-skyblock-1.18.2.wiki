# sea_level
default 64 in overworld, 32? in the nether, 0 in the end, 0 in OG skyblock, min 0, max should be 256 if i'm not mistaken

# disable_mob_generation aquifers_enabled ore_veins_enabled
```
"disable_mob_generation": false, 
"aquifers_enabled": false, 
"ore_veins_enabled": false,
```

from my 0 knowledge these are usually ```false``` to the best of my knowledge

# legacy_random_source
to the best of my knowledge the legacy part refers to old end island generation, its got my baffled what it is not when it is not legacy generation and what the difference between old and new.

this makes a very drastic difference between how island masses look and feel and i'd have to recommend to use ```legacy_random_source": true``` when ever possible

# default_block and default_fluid
default_block; overworld stone, nether netherrack, end end stone, OG skyblock air
default_fluid; overworld water, nether lava, end air, OG skyblock air

# min_y and height
min_y is 0 for overworld, nether, end
and height is 256 for overworld, nether and 128 in the end

# size_horizontal size_vertical  xz_scale y_scale
IIRC these are usually in a 2:1 ratio that generate a rectangle and sample in square

# xz_factor y_factor
after sample are taken from the settings above this is what shrink or stretches the terrain that produce mountains or plains and voids

# bottom_slide target size offset and top_slide target size offset
the 8 most important settings that effect terrain generated.

bottom_slide target size offset cuts off and shapes the bottom of land generated
top_slide target size offset cuts off and shapes the top of land generated

# target 
either smooths by adding (pasting) or removing (cutting) terrain, positive adds negative removes, bigger positive or negative numbers add or remove more or less.

# size 
is the sample size taken and effected

# offset 
lifts or lowers the area that target and size effect, so you can effect within the area or outside of the area
