# Ambientes e estratégia de deploy

**Estado:** não há ambiente de produção/deploy confirmado no snapshot documentado. Este arquivo registra requisitos operacionais para planejar a implantação, não afirma que exista infraestrutura publicada.

## 1. Ambientes esperados

| Ambiente | Objetivo | Estado |
|---|---|---|
| Local | Desenvolvimento e testes manuais | Parcialmente disponível: Compose sobe dependências; aplicações iniciadas separadamente |
| CI | Validar mudanças automaticamente | Workflow GitHub Actions presente; escopo real deve ser conferido no arquivo |
| Staging/homologação | Validar integração próxima da produção | Não definido |
| Produção | Atender usuários reais | Não definido |

## 2. Requisitos antes de produção

- Definir provedor/infraestrutura de hospedagem e topologia dos serviços.
- Definir domínio, TLS, CORS, política de cookies/redirecionamentos e URLs públicas do Keycloak.
- Definir gestão de segredos, rotação e acesso operacional.
- Definir persistência, backup, restauração e retenção do PostgreSQL.
- Definir persistência e recuperação do Redis/BullMQ conforme o impacto de jobs pendentes.
- Definir como executar Web, API e Worker e como verificar liveness/readiness.
- Definir modelo Ollama, capacidade de CPU/GPU/RAM, volume de modelos e limites de concorrência.
- Definir política de atualização de imagens e dependências.
- Definir observabilidade, retenção de logs/traces, alertas e responsáveis por incidentes.
- Definir política de privacidade, retenção e comunicação de uso de IA.
- Executar revisão de segurança e teste de recuperação antes de liberar.

## 3. Estratégia de release proposta

1. CI instala dependências pelo lockfile e executa lint, typecheck, testes e builds relevantes.
2. Revisão de código verifica mudanças em contratos, migrations, autorização e segredos.
3. Gerar artefatos/imagens versionados por commit/tag quando a estratégia de hospedagem for definida.
4. Aplicar migrations de forma controlada, com backup e plano de reversão compatível.
5. Implantar API e Web; iniciar/atualizar Worker de modo compatível com jobs existentes.
6. Verificar health/readiness, autenticação, fluxo de criação e processamento assíncrono.
7. Monitorar erros e latência após release.
8. Em falha, executar rollback da aplicação e seguir procedimento específico de banco; migrations destrutivas não devem ser revertidas automaticamente.

## 4. Backup e recuperação

A política ainda precisa definir:
- frequência e retenção de backups;
- criptografia e localização;
- testes periódicos de restauração;
- RPO/RTO compatíveis com o uso real;
- tratamento de dados pessoais em backups;
- recuperação de jobs pendentes e estados de análise.

Não declarar recuperação garantida sem teste documentado de restauração.

## 5. Incidentes

Para incidentes futuros, registrar:
- impacto e início/fim;
- serviços afetados;
- sintomas e evidências;
- mitigação;
- causa raiz quando identificada;
- ações preventivas e responsáveis.

No MVP de desenvolvimento, priorizar logs estruturados e health checks antes de criar uma plataforma operacional complexa.
