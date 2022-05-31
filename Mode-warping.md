Warping settings, change the parameters to get a better bed adhesion and avoid nozzle collision due to part warping ( like Z hop )

* adhesion_type => brim

From Cura 5.0 :
* material_alternate_walls => True


## Avoid combing
* retraction_combing => off
* retraction_combing_max_distance => 33


## Z hop
* retraction_hop_enabled => True
* retraction_hop => layer_height
* retraction_retract_speed => 50 mm/s
* speed_travel => 100 mm/s