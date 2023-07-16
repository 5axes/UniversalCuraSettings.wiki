Figurine settings for fine details and good cooling

- [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md) = 0.3 * [machine_nozzle_size](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/machine_nozzle_size.md)


- [infill_sparse_density](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_density.md) => 8 %
        
- [fill_perimeter_gaps](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/fill_perimeter_gaps.md) => 'nowhere'
- [skin_outline_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/skin_outline_count.md) => 2
        
- [brim_line_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/brim_line_count.md) => 2
- [wall_line_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/wall_line_count.md) => 3

## speed

- [speed_travel](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/speed_travel.md) => 100 mm/s
- [speed_layer_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/speed_layer_0.md) => 18 mm/s

## support tree enable             
 
- [support_enable](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_enable.md) => True

- [support_tree_enable](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_enable.md) => True

- [support_structure](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_structure.md) => 'tree'  

- [support_tree_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_angle.md) => 45°

- [support_tree_branch_diameter](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_branch_diameter.md) => ([line_width](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/line_width.md)*8)

            if self.Major >= 5 and self.Minor >= 4 :
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_max_diameter) => ([line_width](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/line_width.md)*16) 
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_bp_diameter) => ([line_width](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/line_width.md)*16)
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_tip_diameter) => ([line_width](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/line_width.md)*6)
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_rest_preference) => 'buildplate'         
            else:
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_collision_resolution") => 0.15
                - [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_branch_distance") => 0.5

            


- [support_tree_branch_diameter_angle](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_branch_diameter_angle.md) => 5°

- [support_tree_branch_distance](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_branch_distance.md) => 0.5 mm

- [support_tree_collision_resolution](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_tree_collision_resolution.md) => 0.15  mm   
       
- [support_interface_offset](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/support_interface_offset.md) => ([line_width](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/line_width.md)*0.5)

if Cura release < 5 :

 - [fill_perimeter_gaps](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/fill_perimeter_gaps.md) => 'nowhere'  
            
 - [z_seam_corner](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/z_seam_corner.md) => 'z_seam_corner_weighted'
 
## Z Hop When Retracted

- [retraction_hop_enabled](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_hop_enabled.md) => True

- [retraction_hop](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_hop.md) => [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md)

        
## Print Thin Walls

- [fill_outline_gaps](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/fill_outline_gaps.md) => True
        