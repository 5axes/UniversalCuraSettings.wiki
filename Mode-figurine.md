Figurine settings for fine details and good cooling

        - infill_sparse_density => 8
        
        - fill_perimeter_gaps => nowhere
        - skin_outline_count => 2
        
        - brim_line_count => 2
        - wall_line_count => 3

        - speed_travel => 100
        - speed_layer_0 => 18

## for fine details and good cooling ?
        - infill_sparse_density => 8

## support tree enable             
        - support_enable => True
        - if self.Major == 4 and self.minor < 7 
                - support_tree_enable => True
        - support_structure => 'tree')   
        - support_tree_angle => 45)
            
            
        - support_tree_branch_diameter => (_line_width*8)
        - support_tree_branch_diameter_angle => 5
        - support_tree_branch_distance => 0.5
        - support_tree_collision_resolution => 0.15    
       
        - support_interface_offset => round((_line_width*0.5),1

        - if self.Major < 5 :
                - fill_perimeter_gaps => 'nowhere'  
            
        - z_seam_corner => z_seam_corner_weighted
 
## Z Hop When Retracted
        - retraction_hop_enabled => True
        - retraction_hop => _layer_height

        
## Print Thin Walls
        - fill_outline_gaps => True
        