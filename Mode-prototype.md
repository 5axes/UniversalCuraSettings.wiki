Proptotype settings. List of parameters specific to this type of setting. Intent to obtain a fast and rought result.

# Fast and rought

- [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md) = 0.6 * [machine_nozzle_size](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/machine_nozzle_size.md)

- [infill_sparse_density](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_density.md) = 10 %           
- [wall_line_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/wall_line_count.md)=2
            
if the version de Cura is equal to 4.X  

- [fill_perimeter_gaps](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/fill_perimeter_gaps.md)='nowhere'
            
- [max_skin_angle_for_expansion](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/max_skin_angle_for_expansion.md)=64°
            
## Top Surface Skin Layers
- [roofing_layer_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/roofing_layer_count.md)=0
- [skin_preshrink](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/skin_preshrink.md)=

## Speed   
### Acceleration                     
- [acceleration_enabled](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_enabled.md)=True
- [acceleration_infill](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_infill.md)=1000
- [acceleration_ironing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_ironing.md)=1000
- [acceleration_print_layer_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_print_layer_0.md)=500
- [acceleration_roofing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_roofing.md)=500
- [acceleration_skirt_brim](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_skirt_brim.md)=500
- [acceleration_support_infill](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_support_infill.md)=1000
- [acceleration_topbottom](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_topbottom.md)=1000
- [acceleration_travel](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_travel.md)=1500
- [acceleration_wall_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_wall_0.md)=500
- [acceleration_wall_x](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/acceleration_wall_x.md)=750

### Jerk        
- [jerk_enabled](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_enabled.md)=True
- [jerk_infill](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_infill.md)=15
- [jerk_ironing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_ironing.md)=17.5
- [jerk_layer_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_layer_0.md)=7.5
- [jerk_print_layer_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_print_layer_0.md)=10
- [jerk_support](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_support.md)=15
- [jerk_roofing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_roofing.md)=15
- [jerk_skirt_brim](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_skirt_brim.md)=10
- [jerk_support_infill](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_support_infill.md)=15
- [jerk_topbottom](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_topbottom.md)=15
- [jerk_travel](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_travel.md)=20
- [jerk_wall_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_wall_0.md)=7.5
- [jerk_wall_x](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/jerk_wall_x.md)=15           
 
## rought

- [meshfix_maximum_deviation](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/meshfix_maximum_deviation.md)=0.04

- [meshfix_maximum_resolution](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/meshfix_maximum_resolution.md)=0.4

- [min_infill_area](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/min_infill_area.md)=0

- [min_skin_width_for_expansion](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/min_skin_width_for_expansion.md)=0
 
- [skirt_gap](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/skirt_gap.md)=2

- [skirt_line_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/skirt_line_count.md)=1

if [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md) < ([machine_nozzle_size](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/machine_nozzle_size.md)*0.333):

- [infill_sparse_thickness](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_thickness.md)=[layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md)*2)

 else:

- [infill_sparse_thickness](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_thickness.md)=[layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md)
        