Example of start G-code script for Slic3r:

    M80; enable ATX power
    G28 ; home all axes
    G21 ; set units to millimeters
    G90 ; use absolute coordinates
    M82 ; use absolute distances for extrusion
    
    G4 S10; wait few seconds to give time for heatbed PID to reduce power draw
    G1 X-30 Y-74.51 Z0.5 F4000 E0 ;set position
    M109 S[first_layer_temperature]; heat nozzle
    G4 S10; wait 10 seconds
    G1 X-10 Y-74.51 E5 F200; make like extruding 5mm
    G92 E0; reset extruder

