This package contains the capability to use multiprocessing on many functions in order to speed up computation for higher resolutions. In order to enable this, you must make sure that you only use multiprocessing after checking you are running `__main__`, as in the following code:
```python
if __name__ == '__main__':
    from julia import QuadraticMap
    
    quadratic_map = QuadraticMap()
    quadratic_map.draw_mandelbrot(multiprocessing=True)
```
To enable multiprocessing on a function, simply set `multiprocessing` to `True` as a parameter of the function.