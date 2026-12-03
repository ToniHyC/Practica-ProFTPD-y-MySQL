# Practica-ProFTPD-y-MySQL
Archivos de configuración de instancias EC2 (Ubuntu) de una máquina FTP y otra MariaDB

# IP's usadas en la pŕactica

# Servidor FTP
Pública 3.88.117.36 | Privada 172.31.34.70
# Servidor BD
Pública 54.225.56.112 | Privada 172.31.39.106


# Grupos de Seguridad

# Instancia FTP (3.88.117.36):
	• SSH (TCP 22): 0.0.0.0/0
	• FTP Control (TCP 21): 0.0.0.0/0
	• FTP Pasivo (TCP 25000 - 25100): 0.0.0.0/0
# Instancia DB (54.225.56.112):
	• SSH (TCP 22): 0.0.0.0/0
	• MySQL/Aurora (TCP 3306): 172.31.34.70/32
