[Warping](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/warping.md) settings, change the parameters to get a better bed adhesion and avoid nozzle collision due to part warping ( like Z hop )

- [adhesion_type](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/adhesion_type.md) => brim

From Cura 5.0 :

- [material_alternate_walls](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/material_alternate_walls.md) => True


## Avoid combing

- [retraction_combing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_combing.md) => off
- [retraction_combing_max_distance](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_combing_max_distance.md) => 33 mm


## Z hop

- [retraction_hop_enabled](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_density.md) => True
- [retraction_hop](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_hop.md) => [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md)

- [speed_travel](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/speed_travel.md) => 100 mm/s

## Reduce the Build plate temperature by 20%

- [material_bed_temperature](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/material_bed_temperature.md) => actual material_bed_temperature*0.8
- [material_bed_temperature_layer_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/material_bed_temperature_layer_0.md) => actual material_bed_temperature*0.8  