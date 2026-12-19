# STRATAON Integrations

Official integration guides and examples for STRATAON products.

## VMS Integration & Automation

The STRATAON **miniPLC**, **miniENV** and **smartPDU** feature built-in integration capabilities that simplify connectivity with Video Management Systems (VMS), security platforms and third-party automation systems.

- **Webhooks** — Event-driven notifications and real-time status updates.
- **REST API** — Remote monitoring and control through standard HTTP requests.
- **Token-based authentication** — Authentication of API requests using access tokens.
- **Bidirectional communication** — Send events and receive commands from external platforms.

These capabilities simplify the development of integrated security and automation solutions.

## Available Integrations

### Arteco

Integration between the STRATAON **miniPLC** and the Arteco monitoring platform.

The integration supports bidirectional communication:

- miniPLC sending digital input states to Arteco using Webhooks.
- Arteco sending commands to miniPLC digital outputs using the miniPLC REST API.

Documentation:

- `arteco/miniplc/manual-miniplc-arteco.pdf`

## STRATAON Integration Resources

Additional official integration resources are maintained in dedicated repositories:

- **strataon-mibs** — Official SNMP MIB definitions.
- **strataon-zabbix** — Official Zabbix templates.
- **strataon-prtg** — Official PRTG integration resources.

## Support

Website: https://strataon.com.br  
Technical support: suporte@strataon.com.br

## Security

If you discover a security issue related to a STRATAON product or integration, please contact STRATAON directly rather than opening a public issue.

## License

See the `LICENSE` file for terms applicable to the integration resources contained in this repository.

Copyright © 2026 STRATAON Equipamentos Eletrônicos Ltda.
