Drawing Julia sets is very similar to drawing Mandelbrot sets using this package. The only difference we have to worry about is that in drawing a Julia set we have to make sure to set the parameters of the function, whereas a Mandelbrot set will vary these parameters across the plane. This means we have the following code as a slight modification of the Mandelbrot-drawing code:
```python
from julia import QuadraticMap

quadratic_map = QuadraticMap(c=0)
im = quadratic_map.draw_julia(res_x=1440, res_y=1440)
```
Similarly to drawing a Mandelbrot set, here we construct an instance of the `QuadraticMap` class, but this time we initialise it with a value for c, so the mapping it represents is now f: z |-> z^2. The `draw_julia` method then returns a `PIL.Image.Image` object as with the Mandelbrot drawing method, and we can use various methods from [Pillow documentation](https://pillow.readthedocs.io/en/stable/reference/Image.html) on this object.