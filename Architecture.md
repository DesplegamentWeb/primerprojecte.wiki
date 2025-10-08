### **Architecture**

### **Patrón de Diseño**

    Arquitectura modular basada en componentes PHP

    Separación de concerns: presentación, lógica, estilos

    Estructura MVC implícita

### **Organización de Archivos**

src/
├── css/styles.css      # Estilos globales
├── includes/           # Componentes PHP
│   ├── header.php
│   ├── footer.php
│   ├── nav.php
│   └── form-handler.php
├── js/main.js          # JavaScript cliente
└── index.php           # Punto de entrada

### **Flujo de Datos**

    index.php como controlador principal

    Componentes modulares en includes/

    Procesamiento separado en form-handler.php