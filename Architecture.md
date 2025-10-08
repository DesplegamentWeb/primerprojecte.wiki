### **Architecture**

### **Patrón de Diseño**

    Arquitectura modular basada en componentes PHP

    Separación de concerns: presentación, lógica, estilos

    Estructura MVC implícita

### **Organización de Archivos**

src/
├── css/styles.css      
├── includes/           
│   ├── header.php
│   ├── footer.php
│   ├── nav.php
│   └── form-handler.php
├── js/main.js         
└── index.php           

### **Flujo de Datos**

    index.php como controlador principal

    Componentes modulares en includes/

    Procesamiento separado en form-handler.php