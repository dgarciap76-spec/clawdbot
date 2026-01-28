# PROTOCOLO DE CONEXIÓN A CLAWDBOT PARA TAREAS DE MANUS

**Última actualización:** 2026-01-28
**Propósito:** Permitir que cualquier tarea de Manus se conecte a ClawdBot para enviar emails

---

## 1. OBTENER URL DEL TÚNEL

El túnel de ClawdBot cambia frecuentemente. Para obtener la URL actual:

```
manus-mcp-cli tool call slack_read_channel --server slack --input '{"channel_id": "C09P7PM2L4U", "limit": 5}'
```

Buscar el mensaje más reciente que contenga "Nueva URL túnel".

---

## 2. CONECTAR A CLAWDBOT

### Paso 1: Navegar con token
```
URL: https://[URL_DEL_TUNEL]?token=b8a1d070aadfe0f2c06100abbb246039468f70b9f5d2359a
```

### Paso 2: Si aparece popup de password
- Ingresar: `79.117.174.119`
- - Click en Submit
 
  - ### Paso 3: Verificar conexión
  - - Debe mostrar "Health OK" en el dashboard
   
    - ---

    ## 3. ENVIAR EMAILS

    Ir a la sección Chat de ClawdBot y escribir comandos como:
    ```
    Send an email to info@empresa.com introducing YPlasma's high voltage power supply miniaturization project.
    ```

    ---

    ## 4. PROTOCOLO DE AUTO-RECONEXIÓN

    ### Detectar túnel caído:
    - Error HTTP 503 (Service Unavailable)
    - - Error HTTP 408 (Request Timeout)
      - - Página no carga o timeout
       
        - ### Proceso de reconexión:
        - 1. Leer Slack para obtener nueva URL
          2. 2. Navegar a la nueva URL con el token
             3. 3. Ingresar password si es necesario
                4. 4. Continuar enviando emails
                  
                   5. ---
                  
                   6. ## 5. DATOS DE CONFIGURACIÓN
                  
                   7. ### Credenciales ClawdBot:
                   8. - **Token:** `b8a1d070aadfe0f2c06100abbb246039468f70b9f5d2359a`
                      - - **Password túnel:** `79.117.174.119`
                       
                        - ### Slack:
                        - - **Canal:** `C09P7PM2L4U` (#ai-tools-and-more)
                          - - **Webhook:** `https://hooks.slack.com/services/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`
                           
                            - ### Proyecto:
                            - - **Empresa:** YPlasma
                              - - **Proyecto:** Miniaturización de High Voltage Power Supply
                                - - **Rango HV:** 3kV - 70kV
                                 
                                  - ---

                                  ## 6. DOCUMENTACIÓN RELACIONADA

                                  - **Configuración completa:** Notion - "DAVID GARCIA - MASTER CONFIGURATION FILE"
                                  - - **GitHub:** https://github.com/dgarciap76-spec/clawdbot
                                    - - **Google Drive:** YPlasma/Config/DAVID_MASTER_CONFIG.md
