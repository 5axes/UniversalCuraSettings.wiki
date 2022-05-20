List of parameters specific to this type of setting. First layer settings for a better bed adhesion.

        - speed_layer_0
        - speed_print_layer_0
        - speed_travel_layer_0
        - skirt_brim_speed
        - acceleration_layer_0
        - acceleration_print_layer_0
        - acceleration_travel_layer_0
        - acceleration_skirt_brim
        - jerk_layer_0
        - jerk_print_layer_0
        - jerk_travel_layer_0
        - jerk_skirt_brim
        - retraction_hop_enabled
        - adhesion_type => Brim
        - brim_line_count => math.ceil(brim_width / (skirt_brim_line_width * initial_layer_line_width_factor / 100.0))
        - skirt_brim_line_width

        - initial_layer_line_width_factor
        - brim_gap
        - small_hole_max_size
        - small_feature_speed_factor_0