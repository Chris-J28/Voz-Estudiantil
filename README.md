# Voz Estudiantil UdeG · PMV v1.0

**Foro participativo minimalista para la representación estudiantil anónima y trazable en los Centros Universitarios de la UdeG.**

> Proyecto Integrador · Asignatura **IL351 Innovación y Tecnología** (Equipo 8)  
> *Aviso legal: Prototipo académico independiente desarrollado con fines educativos; sin afiliación institucional oficial con la Universidad de Guadalajara.*

---

## Acerca del proyecto

**Voz Estudiantil UdeG** atiende la desconfianza y opacidad de los canales tradicionales de comunicación universitaria mediante una Aplicación Web Progresiva (PWA) ligera. Permite a los estudiantes reportar problemáticas y respaldar propuestas colectivas sin temor a represalias académicas, ofreciendo a la Coordinación de Carrera un tablero transparente con seguimiento público.

### Características principales del PMV
* **Validación institucional y anonimato criptográfico (`SHA-256`):** Verifica pertenencia mediante correo `@alumnos.udg.mx`, genera un alias aleatorio irreversible (ej. `Voz_#8A2F`) usando la Web Crypto API nativa y descarta por completo el correo e IP (`0%` de rastreo).
* **Feed editorial minimalista (`720 px`):** Interfaz limpia de una sola columna con pestañas de estado (*Todos*, *Recibidos*, *En gestión*, *Resueltos*) y filtros por categoría.
* **Moderación ética y salvaguarda legal (`DDU`):** Filtro determinista contra insultos/difamación, guía preventiva para evitar autoexposición por contexto y canalización automática de casos sensibles (acoso o violencia) hacia la Defensoría de los Derechos Universitarios.
* **Priorización por consenso (`20 apoyos`):** Votación comunitaria única que dispara una alerta prioritaria a Coordinación al alcanzar 20 respaldos.
* **Modo Coordinador Demo y CSAT:** Permite simular la gestión institucional fijando respuestas oficiales y habilitando una valoración de satisfacción (1 a 5 estrellas) al resolverse cada folio.

---

## Cómo probar la demostración en vivo

1. Abre el enlace público desplegado en **GitHub Pages** (o ejecuta `index.html` localmente con *Live Server*).
2. En la pantalla de acceso, ingresa cualquier correo de prueba terminado en `@alumnos.udg.mx` (ejemplo: `demo.estudiante@alumnos.udg.mx`) y pulsa **Continuar de forma anónima**.
3. Haz clic en tu alias en la barra superior (`Voz_#...`) para auditar en tiempo real que el correo y la IP figuran en `null`.
4. Pulsa **Apoyar** en el **folio `#014`** (preconfigurado en `19/20` votos) para observar la activación automática del umbral prioritario.
5. Prueba el botón **+ Publicar** (incluyendo palabras como *acoso* para verificar la redirección preventiva a la DDU) o cambia al **Modo Coordinador** en la barra superior para resolver reportes.

*Nota técnica: Esta versión ejecuta los datos exclusivamente en memoria temporal de sesión (sin base de datos externa), por lo que al recargar la página el tablero regresa a su estado inicial limpio para nuevas demostraciones.*

---

## Tecnologías utilizadas

* **Frontend:** HTML5 semántico, JavaScript ES6+ y Tailwind CSS (CDN).
* **Seguridad:** Web Crypto API (`SubtleCrypto.digest` SHA-256).
* **Estándares:** Contraste accesible WCAG 2.1 AA y criterios de calidad ISO/IEC 25010.

---

## Equipo 8 · Integrantes

* **Christian Jair Gómez Jiménez** — Coordinación general y diseño UX/UI
* **Jesús Eduardo de la Torre Mayorga** — Arquitectura y criptografía SHA-256
* **Juan Manuel Valdez López** — Validación institucional y protocolos legales/DDU
* **Emiliano Gutiérrez Núñez** — Moderación determinista y gestión operativa
* **Aarón Becerra González** — Desarrollo Frontend PWA y métricas
* **Axel Didier Castañeda Gutiérrez** — Accesibilidad WCAG 2.1 AA y validación de campo

---

## Licencia

Este proyecto se distribuye bajo la **Licencia MIT**. Las librerías externas referenciadas (Tailwind CSS y Google Fonts) conservan sus respectivas licencias abiertas.
