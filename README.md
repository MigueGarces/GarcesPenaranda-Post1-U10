# Post-Contenido 1 — Jerarquía de Caché
# Miguel Ángel Garcés Peñaranda - 1152432

## Entorno
- **Sistema Operativo:** Windows 11 / WSL (Ubuntu)

## Tamaños de caché detectados (Checkpoint 1)
- **L1 datos:** 32 KB
- **L2:** 256 KB
- **L3:** 8192 KB (8 MB)

## Compilación
```bash
gcc -O0 -o cache_bench cache_bench.c
```

## Análisis de resultados
A continuación se muestran los tiempos medidos tras ejecutar `cache_bench.c`:


| Size (KB) | Seq ns/byte | Rand ns/elem |
|-----------|-------------|--------------|
| 4         | 1.213       | 1.798        |
| 8         | 1.329       | 1.865        |
| 16        | 1.250       | 1.798        |
| 32        | 1.266       | 2.718        |
| 64        | 1.315       | 1.920        |
| 128       | 1.263       | 1.934        |
| 256       | 1.279       | 2.439        |
| 512       | 1.301       | 3.144        |
| 1024      | 1.255       | 3.614        |
| 4096      | 1.325       | 4.193        |
| 16384     | 1.309       | 17.683       |
| 65536     | 0.965       | 20.458       |

## Análisis Comparativo Secuencial vs Aleatorio (Checkpoint 3)

### 1. Arrays pequeños (≤ 32 KB, dentro de L1)
- **Secuencial:** Mantiene un promedio de ~1.25 ns/byte. La caché L1 absorbe los accesos eficientemente.
- **Aleatorio:** Comienza en ~1.79 ns/elem y sube a 2.71 ns/elem justo al límite de la capacidad de L1 (32 KB), reflejando los primeros fallos de caché (*cache misses*).

### 2. Arrays medianos (64 KB a 4096 KB, entre L2 y L3)
- **Secuencial:** Se mantiene notablemente plano (~1.25 - 1.32 ns/byte). Esto demuestra el excelente trabajo del *hardware prefetcher*, que predice el acceso lineal y trae los datos a L1 antes de que se soliciten.
- **Aleatorio:** El tiempo escala progresivamente desde ~1.92 ns hasta ~4.19 ns/elem. Al saltar de forma impredecible, el sistema empieza a sufrir penalizaciones por buscar datos en L2 y L3.

### 3. Arrays grandes (> 8192 KB, en RAM)
- **Secuencial:** Sorprendentemente cae a 0.965 ns/byte a los 64 MB. Esto indica un ancho de banda masivo optimizado por ráfagas de lectura secuencial del procesador hacia la memoria principal.
- **Aleatorio:** Se dispara drásticamente pasando de ~4.19 ns (en L3) a **17.68 ns** y **20.45 ns/elem** (en RAM). 

## Conclusión
El acceso aleatorio es hasta **20 veces más lento** que el acceso secuencial en tamaños grandes (64 MB). Esto ocurre porque el patrón aleatorio destruye por completo la **localidad espacial**, dejando al *prefetcher* inútil, provocando constantes *cache misses* en todos los niveles de ejecución y obligando al sistema a pagar el costo total de latencia de la memoria RAM y posibles fallos en el TLB (*Translation Lookaside Buffer*).
