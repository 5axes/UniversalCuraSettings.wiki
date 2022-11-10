Settings for small parts.

Issues with bed adhesion -> Reduce acceleration and jerk ?

Example part of that we can qualify of "Small part"


- [layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md) = 0.4 * [machine_nozzle_size](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/machine_nozzle_size.md)

# Small part Mode settings

- [wall_line_count](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/wall_line_count.md)=4
- [infill_sparse_density](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/infill_sparse_density.md)=20%
            
- [adhesion_type](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/adhesion_type.md)='raft'
- [raft_margin](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/raft_margin.md)=2mm
- [raft_surface_layers](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/raft_surface_layers.md)=2)
- [raft_smoothing](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/raft_smoothing.md)=4
- [raft_airgap](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/raft_airgap.md)=[layer_height](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/layer_height.md)*1.3
            
- [retraction_hop_enabled](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/retraction_hop_enabled.md)=True
            
- [small_feature_speed_factor_0](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/small_feature_speed_factor_0.md)=20
- [small_hole_max_size](https://github.com/5axes/UniversalCuraSettings/tree/main/doc/articles/small_hole_max_size.md)=6mm