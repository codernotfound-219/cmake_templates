## Creations:
1. module.v
2. tb_module.cpp
3. CMakeLists.txt

## Editing:

### CMakeLists.txt
- replace all {<-- Edit} with required files

## Building (all from root directory):
1. cmake -B build -G Ninja
2. cmake --build build
3. build/sim_bl
4. gtkwave wave.vcd
