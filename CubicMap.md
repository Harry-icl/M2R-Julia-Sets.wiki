## Public
#### `julia.CubicMap.__init__(a: float = None, b: float = None)`
> The constructor for the class, represents a mapping z |-> z^3 - az + b.
>### Parameters
>a: float
>>The term a in the cubic map.
>
>b: float
>>The term b in the cubic map.


#### `julia.CubicMap.__call__(z: complex)`
>Returns the value of the mapping evaluated at a point z.
>### Parameters
>z: complex
>>The value to apply the map to.
>### Returns
>f(z): complex
>>The result of the mapping application.


#### `julia.CubicMap.derivative(z: complex)`
>Returns the derivative at a given point z.
>### Parameters
>z: complex
>>The point at which to evaluate the derivative.
>### Returns
>f'(z): complex
>>The value of the derivative at the given point.


#### `julia.CubicMap.draw_mandelbrot(res_x=600, res_y=600, iterations=200, x_range=(-3, 3), y_range=(-3, 3), z_max=3, multiprocessing=False, colormap=matplotlib.cm.cubehelix_r) -> PIL.Image.Image`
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


#### `julia.CubicMap.draw_julia(res_x=600, res_y=600, iterations=200, x_range=(-3, 3), y_range=(-3, 3), z_max=3, multiprocessing=False, colormap=matplotlib.cm.cubehelix_r) -> PIL.Image.Image`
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


#### `julia.CubicMap.external_ray(theta, D=20, S=10, R=200, error=0.001) -> np.ndarray`


#### `julia.CubicMap.bottcher(c, n=5) -> complex`


#### `julia.CubicMap.potential(c, n=5) -> complex`


#### `julia.CubicMap.calculate_equipotential(equipotential, res_x=600, res_y=600, x_range=(-3, 3), y_range=(-3, 3), n=5, tol=1e-6)`


#### `julia.CubicMap.draw_equipotential(equipotential, res_x=600, res_y=600, x_range=(-3, 3), y_range=(-3, 3), n=5, tol=1e-6)`