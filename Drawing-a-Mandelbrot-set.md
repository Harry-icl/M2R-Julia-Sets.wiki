First, make sure that you have the package installed by going to [[Getting Started]]. Once you have the package installed in your environment, carry on with this tutorial.

The following code will produce an instance of `PIL.Image.Image` containing the Mandelbrot set for z^2 + c.
```python
from julia import QuadraticMap

quadratic_map = QuadraticMap()
im = quadratic_map.draw_mandelbrot(res_x=1440, res_y=1440)
```
Now let's explain briefly what's going on here, first you construct an instance of the `QuadraticMap` class, this represents a function f: z |-> z^2 + c. The `draw_mandelbrot` method then returns a Pillow `Image` object containing a 1440x1440 image of the Mandelbrot set. In order to show this image in a window we can simply use `im.show()`, and we can save it and modify it in various other ways using methods described in the [Pillow documentation](https://pillow.readthedocs.io/en/stable/reference/Image.html).