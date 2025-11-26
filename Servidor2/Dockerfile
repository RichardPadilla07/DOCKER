# Indicamos la imagen base
FROM python:latest

# Establecer el directorio de trabajo
# WORKDIR /Docker2_2

# Copiar los archivos necesarios al contenedor
COPY app22.py .

# Puerto de la aplicacion (contenedor)
EXPOSE 7000

# Comandos dentro del contenedor
RUN pip install flask

#  Ejecutar la aplicacion en el contenedor
CMD ["python", "app22.py"] 