# 5. Requisitos No Funcionales

---

## 5.1 OBJETIVOS DE NEGOCIO

| Objetivo | Descripción | Tiempo de cumplimiento | Mejora esperada al negocio |
|----------|-------------|------------------------|----------------------------|
| OBJ-01 | Digitalizar y automatizar el proceso de registro de asistentes a eventos culturales, eliminando el registro manual en papel y reduciendo errores de captura | 1 año | Reducción del 70% en tiempo de registro de asistentes, eliminación del 95% de errores de transcripción y pérdida de datos |
| OBJ-02 | Incrementar la asistencia a eventos mediante recordatorios automatizados y una experiencia de inscripción fluida y accesible desde cualquier dispositivo | 1 año | Aumento del 35% en tasa de asistencia efectiva, reducción del 50% en ausencias por olvido o falta de información |
| OBJ-03 | Mejorar la gestión financiera mediante control automatizado de inscripciones pagas, seguimiento de pagos pendientes y generación de reportes contables | 1 año | Incremento del 40% en recuperación de pagos pendientes, reducción de 80% en tiempo de conciliación contable manual |
| OBJ-04 | Optimizar la gestión de certificados de participación mediante generación y descarga automática, eliminando procesos manuales de impresión y entrega | 1 año | Reducción del 90% en tiempo de entrega de certificados, eliminación de costos de impresión física, mejora en satisfacción de participantes |
| OBJ-05 | Facilitar la toma de decisiones estratégicas mediante reportes de asistencia en tiempo real, análisis de tendencias de participación y métricas de eventos | 1 año | Mejora del 60% en capacidad de planificación de eventos futuros, identificación de eventos exitosos, optimización de recursos y presupuesto |

---

## 5.2 RESTRICCIONES DE NEGOCIO

| Restricción | Usuario que expresa la restricción | Justificación |
|-------------|-------------------------------------|---------------|
| El sistema debe estar completamente funcional y en producción dentro de un plazo máximo de 9 meses desde el inicio del proyecto | Director del Centro Cultural / Gerente de Proyectos | Se requiere la plataforma operativa antes de la temporada alta de eventos culturales (septiembre-diciembre) para maximizar su impacto |
| El desarrollo y puesta en producción no debe exceder el presupuesto asignado de $X millones de pesos | Director Financiero / Contador | El centro cultural opera con presupuesto limitado de fondos públicos y patrocinios privados; no hay margen para sobrecostos |
| El sistema no incluirá pasarelas de pago en línea en la fase inicial; los pagos se registrarán manualmente por personal administrativo | Director del Centro Cultural / Coordinador Financiero | Integración con pasarelas de pago requiere trámites legales y financieros que exceden el tiempo disponible; se implementará en fase 2 |
| El proyecto debe desarrollarse utilizando el equipo técnico actual sin contratación de personal externo especializado | Gerente de Recursos Humanos | Restricciones presupuestales impiden contratación externa; se debe capacitar al equipo interno existente |
| El sistema debe permitir registro presencial y remoto de asistentes para adaptarse a eventos híbridos (presenciales y virtuales) | Coordinador de Eventos / Dirección | El modelo de eventos del centro cultural es híbrido post-pandemia; la plataforma debe soportar ambas modalidades |
| La capacitación del personal administrativo y usuarios finales no debe exceder 3 horas por persona | Director Administrativo | El personal tiene agenda apretada y no puede dedicar tiempo extenso a capacitación; el sistema debe ser intuitivo |
| Los reportes de asistencia y métricas de eventos deben estar disponibles en tiempo real para coordinación de logística y planificación | Coordinador de Eventos / Dirección | Las decisiones operativas durante eventos (capacidad, materiales, catering) requieren información actualizada constantemente |

---

## 5.3 RESTRICCIONES DE TECNOLOGÍA

| Restricción | Usuario que expresa la restricción | Justificación |
|-------------|-------------------------------------|---------------|
| El desarrollo del sistema debe realizarse usando tecnologías web modernas y frameworks de código abierto (ej: React/Vue.js + Node.js/Django) | Gerente de Tecnología / Líder Técnico | Reducción de costos de licenciamiento; acceso a amplia comunidad de desarrolladores; facilita mantenimiento futuro |
| Se utilizará base de datos relacional PostgreSQL o MySQL para almacenamiento de datos estructurados de eventos, asistentes y pagos | Gerente de Tecnología / Administrador de Base de Datos | Bases de datos robustas, confiables y gratuitas; adecuadas para consultas complejas y reportes en tiempo real |
| El sistema debe funcionar como aplicación web responsiva sin requerir instalación de aplicaciones móviles nativas en la fase inicial | Gerencia de TI / Coordinador de Eventos | Reducción de costos de desarrollo multiplataforma; acceso universal desde cualquier navegador web sin descargas |
| El sistema debe implementar protocolo HTTPS obligatorio con certificado SSL/TLS válido para todas las comunicaciones | Gerente de Seguridad / Responsable de Protección de Datos | Protección de datos personales y financieros de asistentes; cumplimiento con Ley 1581 de 2012 de protección de datos |
| El sistema debe ser compatible con dispositivos móviles (smartphones y tablets) manteniendo funcionalidad completa y navegación fluida | Usuarios finales (Asistentes a eventos) | Mayoría de usuarios se registran desde dispositivos móviles; necesidad de experiencia optimizada en pantallas pequeñas |
| Debe permitir carga de archivos adjuntos (documentos de identidad, comprobantes de pago) en formatos PDF, JPG, PNG con tamaño máximo de 5MB | Personal administrativo / Coordinador Financiero | Necesidad de validar identidad de asistentes y verificar comprobantes de pago para eventos con cupo limitado o pagos pendientes |
| El sistema debe consumir recursos de servidor moderados para funcionar en infraestructura de hosting compartido económico | Gerencia de TI / Director Financiero | Presupuesto limitado para infraestructura; necesidad de optimizar costos operativos mensuales de hosting y servidores |
| Toda comunicación con APIs externas (envío de correos, SMS, generación de PDFs) debe usar protocolos seguros y servicios confiables | Gerente de Tecnología / Responsable de Seguridad | Protección de datos personales de asistentes; prevención de fugas de información o accesos no autorizados |

---

## 5.4 REQUISITOS SIGNIFICATIVOS DE ARQUITECTURA

| Código | Categoría | Descripción |
|--------|-----------|-------------|
| RNF001 | Usabilidad | La interfaz de registro de asistentes debe ser clara, intuitiva y completable en menos de 3 minutos sin ayuda externa, con formularios progresivos que guíen al usuario paso a paso |
| RNF002 | Seguridad | El sistema debe implementar autenticación segura mediante correo electrónico y contraseña, con encriptación de credenciales usando bcrypt o Argon2; debe incluir recuperación de contraseña por correo |
| RNF003 | Seguridad | El sistema debe implementar control de acceso basado en roles (RBAC) distinguiendo entre: Asistente (registro/consulta), Coordinador de Eventos (gestión eventos), Administrador (control total) |
| RNF004 | Eficiencia de Desempeño | El sistema debe responder a las acciones del usuario en menos de 3 segundos para operaciones normales (registro, consultas) y menos de 5 segundos para generación de certificados o reportes |
| RNF005 | Fiabilidad | El sistema debe mantener disponibilidad del 99% mensual con especial énfasis durante periodos críticos de inscripción (semanas previas a eventos importantes) sin caídas ni interrupciones |
| RNF006 | Eficiencia de Desempeño | El sistema debe soportar al menos 500 usuarios concurrentes durante picos de inscripción sin degradación significativa del rendimiento (tiempo de respuesta debe mantenerse bajo 5 segundos) |
| RNF007 | Portabilidad | El sistema debe funcionar correctamente en navegadores Chrome, Firefox, Edge y Safari en sus dos últimas versiones estables, sin comportamientos inesperados ni pérdida de funcionalidad |
| RNF008 | Usabilidad / Portabilidad | La interfaz debe adaptarse responsivamente a diferentes tamaños de pantalla (desktop ≥1024px, tablet 768-1023px, smartphone <768px) con funcionalidad completa y sin scroll horizontal excesivo |
| RNF009 | Adecuación Funcional | El sistema debe permitir adjuntar archivos de comprobantes de pago o documentos de identidad en formatos PDF, JPG, PNG con validación de tipo MIME y tamaño máximo de 5MB por archivo |
| RNF010 | Adecuación Funcional | Los recordatorios de eventos deben enviarse automáticamente vía correo electrónico 7 días, 3 días y 1 día antes del evento, con opción de personalización por tipo de evento |
| RNF011 | Seguridad | Datos personales (nombres, correos, teléfonos, documentos de identidad) deben estar encriptados en base de datos usando AES-256; contraseñas deben usar hash bcrypt/Argon2 con salt |
| RNF012 | Mantenibilidad | El código debe seguir estándares de programación del lenguaje utilizado, estar documentado con comentarios en funciones críticas, usar nombres descriptivos y mantener separación de responsabilidades |
| RNF013 | Fiabilidad | El sistema debe realizar backups automáticos diarios de la base de datos con retención de 30 días, almacenamiento en ubicación externa segura, y capacidad de restauración en menos de 2 horas |
| RNF014 | Seguridad / Mantenibilidad | El sistema debe registrar todas las acciones críticas (registro de eventos, modificación de inscripciones, cancelaciones, cambios financieros) en logs de auditoría con fecha, hora, usuario y acción |
| RNF015 | Usabilidad / Accesibilidad | El sistema debe cumplir con estándares básicos de accesibilidad web WCAG 2.1 nivel AA, incluyendo contraste de colores, navegación por teclado y compatibilidad con lectores de pantalla |
| RNF016 | Eficiencia de Desempeño | El sistema debe iniciar con soporte para 50-100 eventos simultáneos activos y tener capacidad de escalar a más de 500 eventos sin rediseño arquitectónico significativo |
| RNF017 | Eficiencia de Desempeño | El sistema debe manejar bases de datos con más de 50,000 registros de asistentes históricos manteniendo tiempos de consulta y generación de reportes bajo 5 segundos |
| RNF018 | Mantenibilidad | El sistema debe permitir actualizaciones modulares sin interrupción del servicio mediante despliegue de versiones en horarios de bajo tráfico (madrugada) con rollback automático ante fallos |
| RNF019 | Adecuación Funcional | El sistema debe generar certificados de participación en formato PDF con diseño personalizable (logo del centro cultural, firma digital, QR de validación) y descarga instantánea |
| RNF020 | Usabilidad | El sistema debe solicitar confirmación explícita del usuario antes de ejecutar acciones irreversibles como cancelación de inscripción, eliminación de eventos o cambios en estado de pagos |
| RNF021 | Usabilidad | El sistema debe mostrar mensajes de error claros en español, específicos y orientados al usuario (no técnicos), indicando el problema y pasos para resolverlo |
| RNF022 | Seguridad | El sistema debe utilizar protocolo HTTPS para el 100% de las comunicaciones, con certificado SSL/TLS válido y renovación automática para garantizar cifrado continuo |
| RNF023 | Compatibilidad | El sistema debe cumplir con la Ley 1581 de 2012 de protección de datos personales, incluyendo consentimiento informado, políticas de privacidad visibles y mecanismos de acceso/rectificación/eliminación |
| RNF024 | Adecuación Funcional | El sistema debe generar reportes de asistencia, métricas de eventos (inscritos vs asistentes reales, tasa de conversión, ingresos) y estadísticas exportables en Excel y PDF |

---

## 5.5 ESCENARIOS DE CALIDAD

### 5.5.1 Eficiencia de Desempeño (Rendimiento)

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-001 | Usuario final (Asistente a evento) | Solicitud de registro en evento cultural disponible con formulario de inscripción completo | Sistema completo (frontend + backend) | Operación normal con ≤100 usuarios concurrentes | El sistema procesa el registro, valida datos, almacena información y confirma inscripción exitosa | Tiempo de respuesta ≤ 3 segundos desde envío hasta confirmación |
| EC-002 | Coordinador de Eventos / Administrador | Solicitud de generación de reporte de asistencia de un evento con 200 inscritos y 150 asistentes confirmados | Módulo de reportes y base de datos | Operación normal con base de datos con ≤50,000 registros históricos | El sistema genera reporte con estadísticas (tasa de asistencia, ingresos, perfil de asistentes) y lo presenta en pantalla | Tiempo de respuesta ≤ 5 segundos para reportes estándar con datos consolidados |
| EC-003 | Múltiples usuarios finales | Pico de inscripciones simultáneas durante apertura de registro de evento popular (concierto, conferencia magistral) | Sistema completo (servidor web, base de datos, load balancer) | Pico de uso con 500 usuarios concurrentes registrándose simultáneamente | El sistema mantiene funcionalidad completa sin errores, rechazos de conexión ni tiempos de espera excesivos; todas las inscripciones se procesan | Usuarios simultáneos ≥ 500 con tiempo de respuesta ≤ 5 segundos; tasa de éxito de transacciones ≥ 99% |
| EC-004 | Administrador del sistema | Crecimiento del catálogo de eventos de 50 a 500 eventos activos y archivados en base de datos | Sistema completo (base de datos, índices, consultas) | Escalabilidad a mediano plazo (2-3 años de operación continua) | El sistema mantiene rendimiento óptimo en consultas, búsquedas y reportes sin necesidad de rediseño arquitectónico | Eventos activos ≥ 500 sin degradación; consultas y reportes en ≤ 5 segundos |
| EC-005 | Administrador del sistema | Crecimiento de base de datos de 10,000 a 50,000+ registros históricos de asistentes | Base de datos y sistema de indexación | Escalabilidad según acumulación de datos históricos | El sistema mantiene velocidad de consultas y generación de reportes mediante índices optimizados y queries eficientes | Registros ≥ 50,000 con tiempo de consulta ≤ 5 segundos; reportes históricos en ≤ 10 segundos |

---

### 5.5.2 Fiabilidad (Disponibilidad)

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-006 | Usuario final (cualquier rol) | Intento de acceso al sistema en cualquier momento del día o noche para inscribirse o consultar eventos | Sistema completo (frontend, backend, base de datos, servidor) | 24/7 durante todo el año con énfasis en periodos de inscripción activa | El sistema está disponible y funcional, permitiendo login, registro de eventos, consultas y descarga de certificados sin interrupciones | Disponibilidad ≥ 99% mensual medida con uptime monitoring; máximo 7.2 horas de inactividad por mes |
| EC-007 | Administrador del sistema / DBA | Fallo crítico del servidor, corrupción de base de datos o ataque de denegación de servicio (DDoS) | Base de datos, sistema de backups y plan de recuperación ante desastres | Evento inesperado o malicioso (fallo de hardware, ataque cibernético, error humano crítico) | El sistema restaura información desde el backup automático más reciente; personal técnico recibe alerta automática y activa plan de contingencia | Recuperación completa en < 2 horas; pérdida máxima de 24 horas de datos (último backup diario); notificación automática al equipo técnico |

---

### 5.5.3 Seguridad

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-008 | Usuario (Asistente o Coordinador) | Creación de cuenta nueva o cambio de contraseña existente en el sistema | Módulo de autenticación y base de datos de usuarios | Operación normal durante registro o gestión de cuenta | El sistema encripta la contraseña usando algoritmo bcrypt o Argon2 antes de almacenarla; contraseña plana nunca se guarda ni es accesible | 100% de contraseñas encriptadas con salt único; verificación mediante auditoría de código y base de datos |
| EC-009 | Usuario (Asistente) | Intento de acceder a funcionalidades administrativas (gestión de eventos, modificación de pagos, generación de reportes) sin permisos | Sistema de control de acceso basado en roles | Operación normal con usuario autenticado con rol "Asistente" | El sistema deniega el acceso inmediatamente, registra el intento en logs de auditoría y muestra mensaje de permisos insuficientes | 100% de intentos de acceso no autorizado bloqueados; solo funcionalidades del rol asignado son accesibles; logs completos de intentos |
| EC-010 | Auditor interno / Responsable de cumplimiento | Revisión de actividades críticas del sistema (inscripciones, cancelaciones, cambios de pago, eliminación de eventos) | Módulo de auditoría y logs del sistema | Auditoría periódica (mensual) o investigación de incidente | El sistema proporciona logs completos e inmutables con fecha/hora, usuario, acción, datos modificados y dirección IP | Registro del 100% de acciones críticas con trazabilidad completa; logs protegidos contra modificación; consultas eficientes por fecha/usuario/acción |
| EC-011 | Oficial de cumplimiento legal / Asesor jurídico | Verificación de cumplimiento con Ley 1581 de 2012 de protección de datos personales en Colombia | Sistema completo (almacenamiento, procesamiento y transmisión de datos personales) | Revisión de cumplimiento normativo ante auditoría legal o solicitud de autoridad | El sistema cumple con requisitos de consentimiento informado, políticas de privacidad, derechos ARCO (Acceso, Rectificación, Cancelación, Oposición) y seguridad de datos | Cumplimiento normativo del 100%; políticas de privacidad visibles; mecanismos de consentimiento implementados; aprobación en auditorías legales |
| EC-012 | Atacante externo / Analista de seguridad (prueba de penetración) | Intento de interceptar comunicación entre navegador del usuario y servidor para robar credenciales o datos personales (ataque man-in-the-middle) | Canales de comunicación entre cliente y servidor (HTTPS) | Operación normal con transmisión de datos sensibles (login, registro, pagos) | Toda la comunicación está cifrada con HTTPS usando certificado SSL/TLS válido; datos no pueden ser leídos en tránsito sin las claves privadas del servidor | 100% del tráfico usa HTTPS con TLS 1.2+; ninguna comunicación en HTTP sin cifrar; certificado SSL válido y renovado automáticamente |

---

### 5.5.4 Usabilidad

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-013 | Usuario final (Asistente nuevo sin experiencia previa) | Primera interacción con el sistema para inscribirse a un evento cultural sin ayuda externa | Interfaz de usuario de registro de eventos | Usuario nuevo sin capacitación previa, accediendo desde dispositivo móvil | El usuario completa el proceso de registro (crear cuenta, seleccionar evento, llenar formulario, confirmar inscripción) de forma intuitiva sin abandonar el proceso | ≥ 80% de usuarios nuevos completan inscripción en < 5 minutos; tasa de abandono < 15%; capacitación no requerida |
| EC-014 | Usuario final (Asistente o Coordinador) | Acceso al sistema desde smartphone Android o iOS para registrarse, consultar eventos o descargar certificado | Interfaz de usuario responsiva (diseño mobile-first) | Usuario en movimiento con dispositivo móvil (pantalla 5-6.5 pulgadas) y conexión 4G | La interfaz se adapta perfectamente al tamaño de pantalla manteniendo legibilidad, navegación táctil optimizada y funcionalidad completa sin zoom | Funcional en pantallas ≥ 360px de ancho; botones táctiles ≥ 44px; navegación por gestos intuitiva; sin scroll horizontal |
| EC-015 | Coordinador de Eventos | Intento de cancelar evento con 50 inscritos confirmados o eliminar inscripción con pago confirmado | Módulo de gestión de eventos e inscripciones | Operación normal con intención de ejecutar acción irreversible con impacto en múltiples usuarios | El sistema solicita confirmación explícita con advertencia clara de consecuencias (notificación a inscritos, reembolsos, etc.) antes de ejecutar | Confirmación obligatoria en 100% de acciones críticas con impacto múltiple; diálogos claros explicando consecuencias; opción de cancelar acción |
| EC-016 | Usuario final (cualquier rol) | Error de validación en formulario de registro (campo obligatorio vacío, correo con formato incorrecto, documento de identidad inválido) | Formularios de entrada de datos (registro, inscripción, perfil) | Operación normal durante ingreso de información con errores de usuario | El sistema muestra mensajes de error claros en español, específicos por campo, con íconos visuales y sugerencias de corrección inmediatas | Mensajes de error en español; validación en tiempo real; ≥ 90% de usuarios corrigen errores sin ayuda externa; ejemplos de formato correcto |
| EC-017 | Usuario final (Asistente hispanohablante) | Uso completo del sistema en idioma español (navegación, mensajes, notificaciones, certificados) | Toda la interfaz de usuario, mensajes del sistema y comunicaciones | Operación normal en región hispanohablante (Colombia) | El 100% de la interfaz, mensajes, correos, certificados y documentación está en español correcto, profesional y sin anglicismos innecesarios | 100% de contenido en español; terminología apropiada al contexto cultural colombiano; comprensión sin ambigüedades |

---

### 5.5.5 Portabilidad (Compatibilidad)

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-018 | Usuario final (cualquier rol) | Acceso al sistema desde diferentes navegadores web (Chrome, Firefox, Edge, Safari, Opera) | Interfaz de usuario (HTML, CSS, JavaScript) | Operación normal con navegadores modernos (últimas 2 versiones estables) | El sistema funciona correctamente con diseño consistente, interacciones funcionales y sin bugs críticos en todos los navegadores soportados | Compatibilidad verificada en Chrome, Firefox, Edge, Safari (últimas 2 versiones); sin diferencias visuales críticas ni bugs bloqueantes |
| EC-019 | Usuario final (cualquier rol) | Acceso al sistema desde diferentes tipos de dispositivos (PC escritorio, laptop, tablet Android/iPad, smartphone Android/iOS) | Sistema completo con diseño responsivo | Operación normal con variedad de dispositivos, tamaños de pantalla (5" a 27") y sistemas operativos | El sistema se adapta al dispositivo manteniendo funcionalidad completa, experiencia consistente y usabilidad óptima sin necesidad de aplicación nativa | Funcionalidad completa en dispositivos con pantalla ≥ 360px; pruebas exitosas en 10+ dispositivos representativos; diseño adaptativo fluido |

###############################################################################################################################################################

### 5.5.6 Mantenibilidad

| ID | Fuente | Estímulo | Artefacto | Ambiente | Respuesta | Medida de la Respuesta |
|----|--------|----------|-----------|----------|-----------|------------------------|
| EC-020 | Desarrollador / Equipo de mantenimiento | Solicitud de cambio menor en lógica de negocio (ej: cambiar tiempo de recordatorio de eventos de 7 días a 10 días antes) | Código fuente del módulo de notificaciones | Mantenimiento correctivo o evolutivo solicitado por Coordinador de Eventos | El código está modularizado, parámetros configurables separados de lógica, documentación clara; cambio se realiza sin efectos secundarios ni bugs | Cambios menores completados en ≤ 2 horas-hombre; código sigue estándares del lenguaje; tests unitarios pasan; sin regresiones |
| EC-021 | Desarrollador / Equipo de mantenimiento | Necesidad de agregar nueva funcionalidad (ej: envío de recordatorios por SMS además de correo electrónico) | Arquitectura del sistema (módulo de notificaciones, integraciones externas) | Mantenimiento evolutivo solicitado por Director del Centro Cultural | La arquitectura modular permite agregar funcionalidad mediante nuevos módulos/servicios sin modificar código existente extensivamente; interfaces bien definidas | Nueva funcionalidad agregada en ≤ 40 horas-hombre; sin breaking changes; extensibilidad arquitectónica demostrada; código nuevo integrado limpiamente |
| EC-022 | Personal técnico / Administrador de sistemas | Actualización de versión del framework backend o dependencias de seguridad críticas | Sistema completo (código, dependencias, configuración) | Mantenimiento preventivo trimestral o actualización de emergencia por vulnerabilidad de seguridad | El sistema permite actualizaciones modulares; tests automatizados validan funcionalidad; rollback automático si falla despliegue; actualización sin interrupción en horario de bajo tráfico | Actualización exitosa en < 4 horas incluyendo pruebas; downtime ≤ 15 minutos; rollback automático funcional; logs completos del proceso |