Hi Mario,

Thank you for describing the problems with settings parameters. Now I see that a large number of tracing parameters can cause difficulties with values editing and events handling caused by their editing. Perhaps these problems can be solved more easily if we reduce the number of required settings parameters for the MedialAxisTracer. There is a list of required parameters for MedialAxisTracer with short descriptions, the importance (in the sense of the probability that the parameter has to be adjusted) of the parameter decreases with increasing position in the list:
`line_gap` is the distance between nearest traces
`connected` is the flag that indicate if the traces have to be connected in continuous line or should be as closed or disconnected curves
`density` is the number of points which have to be used for polygon borders interpolation
`min_length` is the parameter which set minimal length of separate traces
`simplify_tol` is the distance which is used for simplification of Medial Axis Transformation of input polygon
`smoothness` is the number of passes to perform smoothing, the smoothing performs by averaging of points inside frame
`frame_size` is the size of sliding window for smoothing
`resolution`, `cap_style`, `join_style` is the parameters of ` shapely.geometry.base.BaseGeometry.buffer` function
In general, all these parameters have significant influence on the tracing results depends on shape of input polygon, but I believe that we can use default values for `resolution = 16`, `cap_style = 1`, `join_style = 1`. These values can be used for most cases and should be changed only in case of very fine-tuning. Thanks!
