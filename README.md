# Pré-consulta · Dr. Adriano Fabri Domingues

Página pública do formulário de pré-consulta (aberta pelo link enviado ao paciente: `?t=<token>`).

- A página só exibe o formulário; as respostas são enviadas ao Apps Script "Pré-Consulta – Paciente" (planilha no Google Drive do consultório).
- Nenhum dado de paciente fica guardado neste repositório.
- Hospedada fora do Google para evitar o erro do Google quando o celular tem várias contas conectadas.

## Histórico de versões

- **1.1.0 (04/12/2026)** — Etapa "Sobre você": CPF, telefone (celular com DDD) e CEP passam a ser obrigatórios, com máscara e validação (CPF pelos dígitos verificadores; recusa CPF com todos os dígitos iguais). O CPF não é gravado no rascunho do aparelho (LGPD): quem retoma um rascunho digita de novo antes de enviar. Os três campos seguem para o Apps Script junto com as demais respostas, sem mudança no servidor.
