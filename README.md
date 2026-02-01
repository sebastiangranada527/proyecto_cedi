# Proyecto CEDI - Infraestructura Big Data

Sistema de procesamiento de datos históricos de pedidos usando tecnologías Big Data (Hadoop, Spark, NiFi, Jupyter).

## 📋 Requisitos Previos

Antes de comenzar, asegúrate de tener instalado:

- **Docker** (versión 20.10 o superior)
- **Docker Compose** (versión 1.29 o superior)
- **Git** (para clonar el repositorio)
- Al menos **8 GB de RAM** disponible
- **20 GB** de espacio en disco

### Verificar instalación de Docker

```bash
docker --version
docker-compose --version
```

## 🚀 Guía de Ejecución Paso a Paso

### Paso 1: Clonar el Repositorio

```bash
git clone https://github.com/sebastiangranada527/proyecto_cedi.git
cd proyecto_cedi
```

### Paso 2: Verificar Datos de Entrada

Asegúrate de que el archivo de datos esté en su lugar:

```bash
ls -lh nifi_datos/historicos_pedidos.csv
```

Si el archivo no existe, coloca tu archivo CSV de pedidos en la carpeta `nifi_datos/`.

### Paso 3: Iniciar los Servicios

Inicia todos los contenedores en segundo plano:

```bash
docker-compose up -d
```

Este comando iniciará 6 servicios:
- NameNode (HDFS)
- DataNode (HDFS)
- Spark Master
- Spark Worker
- Apache NiFi
- Jupyter Notebook

### Paso 4: Verificar Estado de los Servicios

Espera 1-2 minutos para que todos los servicios se inicien completamente, luego verifica:

```bash
docker-compose ps
```

Todos los servicios deben mostrar estado `Up` o `running`.

### Paso 5: Acceder a las Interfaces Web

Abre tu navegador y verifica que todas las interfaces estén disponibles:

1. **HDFS NameNode UI**: http://localhost:9870
   - Verifica que el DataNode esté activo en la pestaña "Datanodes"

2. **Spark Master UI**: http://localhost:8080
   - Verifica que haya 1 Worker activo

3. **Apache NiFi**: http://localhost:8081/nifi
   - Puede tardar 2-3 minutos en estar listo

4. **Jupyter Notebook**: http://localhost:8888
   - Necesitarás el token (ver siguiente paso)

### Paso 6: Obtener Token de Jupyter

Para acceder a Jupyter Notebook, necesitas el token de autenticación:

```bash
docker-compose logs jupyter-spark | grep token
```

Busca una línea similar a:
```
http://127.0.0.1:8888/?token=abc123def456...
```

Copia el token y úsalo para acceder a Jupyter.

### Paso 7: Crear Estructura de Directorios en HDFS

Accede al contenedor NameNode y crea los directorios necesarios:

```bash
docker exec -it namenode bash
```

Dentro del contenedor, ejecuta:

```bash
hdfs dfs -mkdir -p /data/input
hdfs dfs -mkdir -p /data/output
hdfs dfs -mkdir -p /data/processed
hdfs dfs -ls /
exit
```

### Paso 8: Cargar Datos a HDFS

Hay dos opciones para cargar datos:

**Opción A: Usar NiFi (Recomendado para flujos automatizados)**
1. Accede a NiFi: http://localhost:8081/nifi
2. Diseña un flujo para leer de `/opt/nifi/data_datos/historicos_pedidos.csv`
3. Configura un procesador PutHDFS apuntando a `hdfs://namenode:9000/data/input/`

**Opción B: Cargar manualmente desde el contenedor**

```bash
# Copiar archivo al contenedor NameNode
docker cp nifi_datos/historicos_pedidos.csv namenode:/tmp/

# Subir a HDFS
docker exec -it namenode hdfs dfs -put /tmp/historicos_pedidos.csv /data/input/

# Verificar la carga
docker exec -it namenode hdfs dfs -ls /data/input/
```

### Paso 9: Procesar Datos con PySpark

Accede a Jupyter Notebook (http://localhost:8888) y crea un nuevo notebook con el siguiente código:

```python
from pyspark.sql import SparkSession

# Crear sesión de Spark conectada al cluster
spark = SparkSession.builder \
    .appName("Analisis Pedidos CEDI") \
    .master("spark://spark-master:7077") \
    .config("spark.executor.memory", "1g") \
    .getOrCreate()

# Leer datos desde HDFS
df = spark.read.csv(
    "hdfs://namenode:9000/data/input/historicos_pedidos.csv",
    header=True,
    inferSchema=True
)

# Ver primeras filas
df.show(5)

# Ver esquema de datos
df.printSchema()

# Análisis básico
print(f"Total de registros: {df.count()}")
df.describe().show()
```

### Paso 10: Monitorear Trabajos de Spark

Mientras ejecutas código en Jupyter, puedes monitorear los trabajos:

- **Spark Master UI**: http://localhost:8080 (ver aplicaciones registradas)
- **Spark Job UI**: http://localhost:4040 (ver detalles del trabajo actual)

## 🔍 Verificación de Ejecución Exitosa

Verifica que todo esté funcionando correctamente:

```bash
# 1. Verificar que todos los contenedores estén corriendo
docker-compose ps

# 2. Verificar logs (no debe haber errores críticos)
docker-compose logs --tail=50

# 3. Verificar archivos en HDFS
docker exec namenode hdfs dfs -ls -R /data/

# 4. Verificar conectividad de Spark
docker exec spark-master spark-submit --version
```

## 📊 Ejemplo de Análisis Completo

Notebook de ejemplo para analizar pedidos por categoría:

```python
# Leer datos
df = spark.read.csv("hdfs://namenode:9000/data/input/historicos_pedidos.csv",
                    header=True, inferSchema=True)

# Análisis por categoría
categoria_stats = df.groupBy("CATEGORIA") \
    .agg(
        count("*").alias("total_pedidos"),
        sum("CANTIDAD DESPACHADA").alias("total_despachado"),
        avg("COSTO TOTAL").alias("costo_promedio")
    ) \
    .orderBy("total_pedidos", ascending=False)

categoria_stats.show()

# Guardar resultados en HDFS
categoria_stats.write.mode("overwrite").csv(
    "hdfs://namenode:9000/data/output/analisis_categorias"
)
```

## 🛑 Detener los Servicios

Para detener todos los servicios:

```bash
docker-compose down
```

Para detener y eliminar volúmenes (⚠️ esto borrará datos en HDFS):

```bash
docker-compose down -v
```

## 🐛 Solución de Problemas

### Los servicios no inician

```bash
# Ver logs detallados
docker-compose logs [nombre-servicio]

# Reiniciar un servicio específico
docker-compose restart [nombre-servicio]
```

### Error "Cannot connect to Spark Master"

1. Verifica que Spark Master esté corriendo: `docker-compose ps spark-master`
2. Revisa los logs: `docker-compose logs spark-master`
3. En Jupyter, usa la URL correcta: `spark://spark-master:7077`

### Error "Connection refused to NameNode"

1. Espera 1-2 minutos más (NameNode tarda en iniciar)
2. Verifica el estado: `docker exec namenode hdfs dfsadmin -report`
3. Si persiste: `docker-compose restart namenode`

### NiFi no carga

NiFi requiere más tiempo de inicio (2-3 minutos). Verifica logs:

```bash
docker-compose logs -f nifi
```

### Jupyter pide contraseña

Usa el token obtenido con:

```bash
docker-compose logs jupyter-spark | grep token
```

### Memoria insuficiente

Si los contenedores se reinician constantemente, aumenta la memoria de Docker:
- Docker Desktop: Settings → Resources → Memory (aumentar a 8 GB)

## 📁 Estructura del Proyecto

```
proyecto_cedi/
├── docker-compose.yml          # Orquestación de servicios
├── hadoop_conf/                # Configuraciones de Hadoop
│   ├── core-site.xml          # Config HDFS
│   └── hdfs-site.xml          # Config HDFS
├── nifi_datos/                 # Datos de entrada
│   └── historicos_pedidos.csv # Archivo de pedidos (17 MB)
├── notebooks/                  # Notebooks de Jupyter
├── CLAUDE.md                   # Documentación técnica
└── README.md                   # Esta guía
```

## 📚 Recursos Adicionales

- **Documentación Hadoop**: https://hadoop.apache.org/docs/current/
- **Documentación Spark**: https://spark.apache.org/docs/latest/
- **Documentación NiFi**: https://nifi.apache.org/docs.html
- **PySpark Guide**: https://spark.apache.org/docs/latest/api/python/

## 📝 Notas Importantes

- Los datos en HDFS se almacenan en volúmenes de Docker. Si ejecutas `docker-compose down -v`, se perderán.
- El archivo `historicos_pedidos.csv` no está en Git (archivo grande). Asegúrate de tenerlo localmente.
- Todos los servicios usan la red `bigdata-network` y se comunican por nombre de contenedor.
- El puerto 4040 de Spark Job UI solo está disponible cuando hay un trabajo activo.

## 🤝 Contribuciones

Si encuentras problemas o mejoras, abre un issue en el repositorio de GitHub.

## 📄 Licencia

Este proyecto es para fines educativos y de procesamiento de datos internos del CEDI.
