# 💱 Convertidor de Divisas Argentina

Aplicación web desarrollada en **Vue.js** que permite convertir entre las principales monedas del mercado internacional con tasas de cambio actualizadas en tiempo real.

![Vue.js](https://img.shields.io/badge/Vue.js-3.x-4FC08D?style=flat-square&logo=vue.js)
![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3-7952B3?style=flat-square&logo=bootstrap)

## 🌟 Características

- ✅ **Tasas en tiempo real** - Datos actualizados automáticamente cada 5 minutos
- 💰 **12 monedas principales** - USD, EUR, GBP, ARS, BRL, CLP, UYU, MXN, JPY, CNY, CHF, CAD
- 🔄 **Conversión instantánea** - Resultados al momento de escribir
- 🇦🇷 **Enfoque argentino** - Tasas populares (USD/ARS, EUR/ARS, BRL/ARS)
- 📱 **Diseño responsive** - Adaptable a dispositivos móviles y desktop
- 🎨 **Interfaz moderna** - Tema Flatly de Bootswatch

## 🚀 Demostración

![Captura del Convertidor de Divisas](captura_conversor.png)

## 📋 Requisitos Previos

- Node.js (versión 14 o superior)
- npm o yarn
- Navegador web moderno

## 🔧 Instalación

1. **Clonar el repositorio**
```bash
git clone https://github.com/JLitte/convertidor-divisas-argentina.git
cd convertidor-divisas-argentina
```

2. **Instalar dependencias**
```bash
npm install
```

3. **Iniciar el servidor de desarrollo**
```bash
npm run serve
```

4. **Abrir en el navegador**
```
http://localhost:8080
```

## 📦 Dependencias Principales

- **Vue.js 3.x** - Framework JavaScript progresivo
- **Bootstrap 5.3** - Framework CSS
- **Axios** - Cliente HTTP para peticiones API
- **ExchangeRate-API** - Proveedor de tasas de cambio

## 🏗️ Estructura del Proyecto

```
convertidor-divisas-argentina/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── assets/
│   ├── components/
│   │   └── CurrencyConverter.vue
│   ├── App.vue
│   └── main.js
├── package.json
└── README.md
```

## 🌐 API Utilizada

Este proyecto utiliza [ExchangeRate-API](https://www.exchangerate-api.com/) para obtener las tasas de cambio.

**Endpoint:** `https://api.exchangerate-api.com/v4/latest/{MONEDA}`

- Sin límite de solicitudes
- No requiere clave API
- Actualización diaria de tasas

## 💻 Uso

1. Ingresa la cantidad a convertir
2. Selecciona la moneda de origen
3. Selecciona la moneda de destino
4. El resultado se calcula automáticamente
5. Usa el botón de intercambio (🔄) para invertir las monedas
6. Actualiza las tasas manualmente con el botón "Actualizar Tasas"

## 🛠️ Scripts Disponibles

```bash
# Servidor de desarrollo
npm run serve

# Compilar para producción
npm run build

# Verificar y corregir archivos
npm run lint
```

## 🎨 Personalización

El proyecto utiliza el tema **Flatly** de Bootswatch. Para cambiar el tema, modifica el enlace en `public/index.html`:
(El mismo que utilizo en el proyecto final profe (guiño guiño))

```html
<link href="https://bootswatch.com/5/[TEMA]/bootstrap.min.css" rel="stylesheet">
```

## 📝 Notas

- Las tasas de cambio se actualizan automáticamente cada 5 minutos
- Los valores están formateados en español argentino (es-AR)
- La aplicación funciona sin conexión después de la primera carga (cache del navegador)


1. Fork el proyecto
2. Crea una rama para tu función (`git checkout -b feature/NuevaCaracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/NuevaCaracteristica`)
5. Abre un Pull Request


## 👤 Autor

**JLitte**

- GitHub: [@JLitte](https://github.com/JLitte)
- [ExchangeRate-API](https://www.exchangerate-api.com/) por proporcionar datos gratuitos
- [Bootswatch](https://bootswatch.com/) por el tema Flatly
- Comunidad de Vue.js
