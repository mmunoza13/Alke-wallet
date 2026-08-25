# Alke Wallet

Aplicación web de simulación de billetera virtual (fintech) desarrollada con HTML, CSS y JavaScript. Permite a los usuarios gestionar su saldo, realizar depósitos, enviar dinero a contactos y visualizar un historial detallado de transacciones, todo con persistencia de datos en el navegador.

##  Características Principales

- **Autenticación**: Pantalla de login con validación de credenciales
- **Tarjeta de resumen financiero**: Visualización del saldo disponible en tiempo real con diseño corporativo.
- **Depósitos**: Carga de fondos con botones de montos rápidos y previsualización del nuevo saldo antes de confirmar.
- **Envío de Dinero**: Transferencias a contactos predefinidos o agregados manualmente, con validación estricta de saldo suficiente.
- **Historial de Transacciones**: Registro cronológico de ingresos y egresos, con un resumen financiero automático (ingresos, egresos y balance).
- **Persistencia**: Uso de `localStorage` para mantener el saldo, los contactos y el historial de movimientos entre sesiones.

## Tecnologías Utilizadas

- **HTML5** & **CSS3** (Diseño responsivo, fondo de cuadrícula animado, estilo corporativo cuadrado).
- **JavaScript** (Lógica de negocio pura separada de la manipulación del DOM, cumpliendo buenas prácticas de arquitectura).
- **jQuery** & **Bootstrap 4.0.0** (Para manejo de eventos, animaciones y estructura base responsiva).
- **Font Awesome** & **Google Fonts (Oxanium)** (Para iconografía y tipografía moderna).

## Estructura de Ramas (Git Flow)

El proyecto sigue una estrategia de ramificación organizada para un desarrollo limpio y colaborativo:

- `main` ➔ Código estable y listo para producción.
- `feature/login` ➔ Desarrollo de la pantalla de autenticación y validación de acceso.
- `feature/depositos` ➔ Implementación de la carga de fondos y actualización del saldo.
- `feature/transacciones` ➔ Funcionalidad de envío de dinero a contactos y visualización del historial.

## ¿Cómo ejecutar el proyecto?

1. Clona este repositorio en tu máquina local:
   ```bash
   git clone https://github.com/tu-usuario/alke-wallet.git
  
2. Navega a la carpeta del proyecto:
   ```bash 
   cd alke-wallet

3. Abre el archivo Login.html en tu navegador web preferido (Chrome, Firefox, Edge, etc.). 
> Nota: No se requiere un servidor local para ejecutar la versión básica, aunque se recomienda usar una extensión como "Live Server" en VS Code para una mejor experiencia.

## Credenciales de Prueba

Para acceder a la aplicación, utiliza las siguientes credenciales:
- Email: admin@alka.com
- Contraseña: 1234

## Estructura de Archivos

alke-wallet/
├── Login.html          # Pantalla de inicio de sesión
├── Menu.html           # Panel principal con saldo y navegación
├── Deposit.html        # Formulario para agregar fondos
├── SendMoney.html      # Interfaz para transferir dinero a contactos
├── Transactions.html   # Historial y resumen de movimientos
└── README.txt          # Documentación del proyecto

## Autor

Desarrollado por Manuel Muñoz como parte de un ejercicio práctico de desarrollo web frontend, enfocándose en la separación de lógica pura y manipulación del DOM.

---
© 2026 Manuel Muñoz. Todos los derechos reservados.
