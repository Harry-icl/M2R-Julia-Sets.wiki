## Public
#### `julia.QuadraticNewtonMap.__init__(quadratic: julia.QuadraticMap)`
> The constructor for the class, represents a Newton mapping for some f: z |-> z^2 + c.
>### Parameters
>quadratic: julia.QuadraticMap
>>The quadratic for which to find the Newton map.


#### `julia.QuadraticNewtonMap.__call__(z: complex)`
>Returns the value of the mapping evaluated at a point z.
>### Parameters
>z: complex
>>The value to apply the map to.
>### Returns
>f(z): complex
>>The result of the mapping application.


#### `julia.QuadraticNewtonMap.draw_mandelbrot(res_x=600, res_y=600, iterations=200, x_range=(-3, 3), y_range=(-3, 3), z_max=3, multiprocessing=False, colormap=matplotlib.cm.cubehelix_r) -> PIL.Image.Image`
>Draws a Mandelbrot set of the mapping with the specified resolution and range of x/y values.
>### Parameters
>res_x: int
>>The horizontal resolution of the image.
>
>res_y: int
>>The vertical resolution of the image.
>
>iterations: int
>>The maximum number of iterations used in calculating the escape time.
>
>x_range: (float, float)
>>The range of x values in the complex number x + yi to consider.
>
>y_range: (float, float)
>>The range of y values in the complex number x + yi to consider.
>
>z_max: float
>>The maximum z value before considering the point to have escaped.
>
>multiprocessing: bool
>>Whether to use parallelisation in calculating the set or not.
>
>colormap: matplotlib.cm
>>The colormap to use in colouring the image.
>### Returns
>im: PIL.Image.Image
>>The image of the Mandelbrot set.


#### `julia.QuadraticNewtonMap.draw_julia(res_x=600, res_y=600, iterations=200, x_range=(-3, 3), y_range=(-3, 3), z_max=3, multiprocessing=False, colormap=matplotlib.cm.cubehelix_r) -> PIL.Image.Image`
>Draws a Julia set of the mapping with the specified parameters.
>### Parameters
>res_x: int
>>The horizontal resolution of the image.
>
>res_y: int
>>The vertical resolution of the image.
>
>iterations: int
>>The maximum number of iterations used in calculating the escape time.
>
>x_range: (float, float)
>>The range of x values in the complex number x + yi to consider.
>
>y_range: (float, float)
>>The range of y values in the complex number x + yi to consider.
>
>z_max: float
>>The maximum z value before considering the point to have escaped.
>
>multiprocessing: bool
>>Whether to use parallelisation in calculating the set or not.
>
>colormap: matplotlib.cm
>>The colormap to use in colouring the image.
>### Returns
>im: PIL.Image.Image
>>The image of the Julia set.


#### `julia.QuadraticNewtonMap.eqpots(res_x=600, res_y=600, x_range=(-3, 3), y_range=(-3, 3), levels=12, res_eqpot=1024, line_weight=1) -> PIL.Image.Image`
