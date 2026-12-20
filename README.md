# Herramientas Hidrogeología · Proyecto 5478

Herramientas web para el equipo de hidrogeología (supervisión Spence).

- **Informe diario PDF**: se pegan los reportes de turno día y noche del grupo de WhatsApp y se descarga el informe diario de perforaciones (formato F-SON-SPC-057).
- El catálogo de pozos va cifrado (AES-256-GCM, PBKDF2); se desbloquea con la clave del equipo, que se comparte solo internamente.

Todo se procesa en el navegador. Solo si el usuario se conecta con su cuenta Microsoft, el informe se guarda en el SharePoint de la organización mediante Microsoft Graph.
