## Configuración inicial del repositorio

El proyecto se inició a partir de un repositorio bifurcado (*fork*). Después de clonarlo, se actualizó la URL del repositorio remoto para vincular el proyecto local con este repositorio de GitHub.

Como el proyecto ya estaba creado y configurado con Maven, únicamente fue necesario descargar las dependencias definidas en el archivo `pom.xml`.

El proyecto utiliza **JUnit 5.13.1** para las pruebas unitarias y **JaCoCo 0.8.15** para generar los informes de cobertura. Estas versiones han sido actualizadas para garantizar su compatibilidad con Java 21.