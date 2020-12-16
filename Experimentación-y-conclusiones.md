# Análisis de tiempos
| Img qnt   | KNN-RTree | KNN-Secuencial |
|-----------|-----------|----------------|
| N = 100   |           |    0.009966    |
| N = 200   |           |    0.0206506   |
| N = 400   |           |    0.0410075   |
| N = 800   |           |    0.0762450   |
| N = 1600  |           |    0.1474498   |
| N = 3200  |           |    0.2948996   |
| N = 6400  |           |    0.5697992   |
| N = 12800 |           |    1.0995984   |

# Conclusiones
No pudimos completar la implementación del algoritmo KNN con Rtree, debido a que los resultados que daba transformar los encodings a boundings no eran como los esperados. Por esta razón solo mostramos los tiempos que demora procesar las imagenes en un algoritmo de KNN-Secuencial.