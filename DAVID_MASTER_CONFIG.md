# DAVID GARCIA - MASTER CONFIGURATION FILE
## YPlasma - High Voltage Power Supply Project

**Última actualización:** 2026-01-28
**IMPORTANTE:** Este archivo contiene TODA la configuración crítica. NO COMPACTAR.

---

## 1. INFORMACIÓN PERSONAL Y EMPRESA

### Usuario
- **Nombre:** David Garcia (dgp)
- - **Empresa:** YPlasma
  - - **Proyecto:** Miniaturización de High Voltage Power Supply
    - - **Enfoque técnico:** Power electronics, HV modules 3kV-70kV
     
      - ### Mac
      - - **Usuario macOS:** dgp
        - - **Modelo:** MacBook Air M4
          - - **Home directory:** /Users/dgp
           
            - ---

            ## 2. CLAWDBOT CONFIGURATION

            ### Token de Gateway
            ```
            b8a1d070aadfe0f2c06100abbb246039468f70b9f5d2359a
            ```

            ### Puerto ClawdBot
            ```
            18789 (local)
            ```

            ### IP Pública (Password Localtunnel)
            ```
            79.117.174.119
            ```

            ---

            ## 3. SLACK WEBHOOKS

            ### Webhook Principal (Canal #ai-tools-and-more) - ACTIVO
            ```
            https://hooks.slack.com/services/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
            ```

            ### Webhook Antiguo (DM) - DEPRECADO
            ```
            https://hooks.slack.com/services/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
            ```

            ---

            ## 4. SCRIPTS DE AUTOMATIZACIÓN

            ### 4.1 Script de Auto-Reconexión del Túnel
            **Ubicación:** `~/reconnect-tunnel.sh`

            ### 4.2 Script de Auto-Aprobación de Nodos
            **Ubicación:** `~/auto-approve-nodes.sh`

            ---

            ## 5. LAUNCH AGENTS (macOS)

            - `~/Library/LaunchAgents/com.clawdbot.tunnel.plist`
            - - `~/Library/LaunchAgents/com.clawdbot.autoapprove.plist`
             
              - ### Comandos útiles
              - ```bash
                launchctl list | grep clawdbot
                launchctl kickstart -k gui/$(id -u)/com.clawdbot.tunnel
                tail -f /tmp/tunnel.log
                ```

                ---

                ## 6. CONTACTOS HV ENVIADOS

                1. Vitrek - info@vitrek.com
                2. 2. XP Power FuG - fug-web-sales@xppower.com
                   3. 3. Wisman HV - Flora@wismanhv.com
                      4. 4. Voltage Multipliers Inc - sales@voltagemultipliers.com
                         5. 5. Pickering Electronics - sales@pickeringrelay.com
                            6. 6. Powerex - globalsales@pwrx.com
                               7. 7. Dynex Semiconductor - powersolutions@dynexsemi.com
                                  8. 8. Stangenes Industries - info@stangenes.com
                                    
                                     9. ---
                                    
                                     10. *Documento creado por Manus para David Garcia - YPlasma*
