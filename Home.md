test

```
cd ${HOME}/acados_osqp6/build
./test/unit_tests
```




```
cmake ..  -DACADOS_UNIT_TESTS=TRUE   \
          -DACADOS_WITH_QPOASES=TRUE \
          -DACADOS_WITH_HPMPC=FALSE \
          -DACADOS_WITH_QPDUNES=TRUE \
          -DACADOS_WITH_OSQP=TRUE \
          -DACADOS_PYTHON=TRUE \
          -DACADOS_EXAMPLES=TRUE \
          -DACADOS_INSTALL_DIR=${HOME}/acados_osqp5
```

```
cmake ..  -DACADOS_UNIT_TESTS=TRUE   \
          -DACADOS_WITH_QPOASES=TRUE \
          -DACADOS_WITH_HPMPC=FALSE \
          -DACADOS_WITH_QPDUNES=TRUE \
          -DACADOS_WITH_OSQP=TRUE \
          -DACADOS_PYTHON=TRUE \
          -DACADOS_EXAMPLES=TRUE \
          -DACADOS_INSTALL_DIR=${HOME}/acados_osqp6
```
