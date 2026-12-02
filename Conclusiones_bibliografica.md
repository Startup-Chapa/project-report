# Conclusiones y recomendaciones

## Conclusiones

- **Validación de la problemática y propuesta de valor:** A lo largo del desarrollo de BiciGo, identificamos la necesidad de contar con alternativas de movilidad urbana que permitan a los estudiantes, trabajadores y ciudadanos realizar desplazamientos cortos de manera práctica, accesible y sostenible. Las entrevistas realizadas permitieron reconocer que la congestión vehicular, los costos de transporte y la pérdida de tiempo representan factores relevantes para nuestros segmentos objetivo, respaldando la pertinencia de nuestra propuesta.

- **Integración del frontend y backend:** Durante el Sprint 4, logramos avanzar en la integración de la aplicación web con los servicios RESTful del backend, reemplazando progresivamente los datos simulados utilizados en entregas anteriores por información obtenida de los servicios desplegados. Esto representó un avance significativo en la evolución del producto, permitiendo una mayor comunicación entre los diferentes módulos y acercándonos a una solución funcional.

- **Aplicación de una arquitectura de software escalable:** La implementación de Domain-Driven Design (DDD) permitió organizar el sistema mediante los Bounded Contexts de IAM, Trip Management, Billing & Subscription, Fleet & Station Management y Maintenance. Esta distribución facilitó la separación de responsabilidades, el desarrollo colaborativo y el mantenimiento del código, estableciendo una base arquitectónica que permite incorporar nuevas funcionalidades en futuras versiones.

- **Mejora de la persistencia y gestión de datos:** La incorporación de migraciones mediante Entity Framework Core, en reemplazo del mecanismo personalizado de creación de tablas, permitió mejorar la gestión de la estructura de la base de datos MySQL. Asimismo, el despliegue del backend en Railway y del frontend mediante Firebase Hosting representó una etapa importante para disponer de entornos accesibles y facilitar la integración de los componentes del sistema.

- **Validación de la experiencia del usuario:** Las entrevistas de validación permitieron identificar apreciaciones positivas relacionadas con la facilidad de navegación, la visualización de tarifas y la utilidad potencial de BiciGo para desplazamientos cotidianos. Sin embargo, también se identificaron oportunidades de mejora relacionadas con la disponibilidad de bicicletas, las opciones de pago, la navegación y la información presentada durante los recorridos. Estos resultados nos permitieron reconocer aspectos que deben seguir mejorándose antes de una implementación comercial.

- **Evaluación de usabilidad y mejora continua:** Mediante las evaluaciones heurísticas, identificamos problemas relacionados con la consistencia visual, la internacionalización, la navegación responsive, la prevención de errores y la diferenciación de funcionalidades según los roles de usuario. Esta evaluación permitió reconocer las limitaciones actuales del producto y establecer prioridades para mejorar su accesibilidad, seguridad y facilidad de uso.

- **Fortalecimiento del trabajo colaborativo:** La aplicación de Scrum, junto con herramientas como Trello y GitHub, permitió organizar las actividades, distribuir responsabilidades y realizar un seguimiento del progreso durante los cuatro Sprints. A pesar de las dificultades de coordinación e integración presentadas durante el desarrollo, el equipo logró adaptar su planificación y atender las observaciones realizadas en las entregas anteriores, fortaleciendo sus competencias técnicas, comunicativas y de liderazgo colaborativo.

- **Consolidación de la propuesta tecnológica:** Con la entrega final del TB2, BiciGo representa una propuesta tecnológica con potencial para contribuir a la movilidad sostenible en Lima Metropolitana. El desarrollo de la Landing Page, la aplicación web, los servicios RESTful y la documentación del proyecto permitió transformar una problemática identificada en una solución de software con funcionalidades implementadas. No obstante, reconocemos que todavía existen aspectos técnicos y operativos que requieren validación adicional antes de su lanzamiento comercial.

## Recomendaciones

- **Fortalecer la seguridad de la aplicación:** Se recomienda continuar mejorando los mecanismos de autenticación y autorización, estableciendo permisos específicos para usuarios, administradores y personal de mantenimiento. Asimismo, resulta importante implementar procesos seguros para la modificación de contraseñas, protección de datos personales y acceso a los recursos del backend.

- **Completar la validación del flujo de alquiler:** Se recomienda realizar pruebas integrales del proceso de localización de bicicletas, inicio del alquiler, validación mediante códigos QR, seguimiento del recorrido, cálculo de tarifas y devolución en estaciones autorizadas. Estas pruebas permitirán identificar posibles inconsistencias entre los Bounded Contexts y mejorar la confiabilidad del servicio.

- **Mejorar la experiencia de usuario y accesibilidad:** Se recomienda atender prioritariamente los problemas identificados durante las evaluaciones heurísticas, especialmente aquellos de mayor severidad. Entre las principales mejoras se encuentran la optimización de la navegación en dispositivos móviles, la consistencia de los componentes visuales, la implementación completa de las traducciones al español e inglés y la presentación de mensajes claros de validación y confirmación.

- **Implementar pruebas automatizadas:** Se recomienda incorporar pruebas unitarias, de integración y de extremo a extremo para verificar el correcto funcionamiento de las funcionalidades del sistema. También sería conveniente establecer procesos de integración y despliegue continuo (CI/CD), con el propósito de detectar errores oportunamente y reducir los riesgos asociados a futuras actualizaciones.

- **Fortalecer la gestión de pagos y suscripciones:** Se recomienda integrar y validar una pasarela de pagos segura que permita gestionar transacciones reales, recargas de saldo y suscripciones. Además, se deberán contemplar mecanismos para manejar pagos rechazados, cancelaciones y posibles inconsistencias en los cobros.

- **Optimizar la infraestructura y persistencia de datos:** Se recomienda establecer mecanismos de monitoreo del backend, copias de seguridad periódicas de la base de datos y procedimientos de recuperación ante fallos. Asimismo, se deberá evaluar el rendimiento de los servicios desplegados en Railway y Firebase Hosting ante un incremento progresivo de usuarios.

- **Ampliar las entrevistas y pruebas con usuarios:** Se recomienda realizar nuevas sesiones de validación con una mayor cantidad de participantes pertenecientes a los segmentos objetivo. Esto permitirá obtener información adicional sobre la facilidad de uso, la disposición de pago, la frecuencia de utilización del servicio y las funcionalidades que generan mayor valor para los usuarios.

- **Establecer alianzas estratégicas:** Se recomienda evaluar posibles convenios con universidades, municipalidades, empresas y establecimientos comerciales para implementar BikePoints en zonas estratégicas de Lima Metropolitana. Estas alianzas permitirían facilitar el acceso al servicio, ampliar progresivamente su cobertura y evaluar la viabilidad operativa del modelo de negocio.

- **Mantener una cultura de mejora continua:** Se recomienda conservar las buenas prácticas de desarrollo, documentación, control de versiones y planificación ágil empleadas durante el proyecto. La actualización constante del Product Backlog y la incorporación de retroalimentación de los usuarios permitirán orientar las futuras versiones de BiciGo hacia las necesidades reales del mercado.

# Bibliografía

Comexperu (2024, 19 de abril) TRANSPORTE PÚBLICO EN LIMA EN RIESGO DE EMPEORAR (AUN) MÁS. ComexPeru. https://www.comexperu.org.pe/articulo/transporte-publico-en-lima-en-riesgo-de-empeorar-aun-mas

Grupo Banco Mundial (2024, 15 de octubre). Modernizar la gestión del tráfico en Lima con apoyo del Banco Mundial [Comunicado de prensa]. Banco Mundial. https://www.bancomundial.org/es/news/press-release/2024/10/15/modernizing-traffic-management-in-lima-with-world-bank-support

LimaComoVamos (2026, 16 de enero) Lima y Callao según sus habitantes (Reporte urbano de percepción ciudadana Edición 15). https://www.limacomovamos.org/wp-content/uploads/2026/01/EncuestaLCV2025.pdf

Ortega, R., Chavez, H. & Borja, M. (2026). Una ciudad desigual: ¿cómo afecta el tráfico la calidad de vida de los estudiantes?. Redacción Nexos. https://nexos.ulima.edu.pe/2026/03/05/una-ciudad-desigual-como-afecta-el-trafico-la-calidad-de-vida-de-los-estudiantes/

# Anexos
En esta sección se presentan los enlaces a los recursos de diseño, presentaciones de equipo y entornos desplegados para el proyecto:
