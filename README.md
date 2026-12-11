# Acompanhamento de Tarefas

App de trabalho com três abas:

- **Apontamentos**: horas por dia, com tipo de serviço (texto livre com sugestões) e total por tipo.
- **Lembretes**: título, data, hora, prioridade e observações; filtro de pendentes, concluídos e atrasados.
- **Cronograma**: os lembretes marcados com "Resolver hoje" entram no dia, com horário planejado e barra de progresso. O que não foi feito aparece em "Ficou de dias anteriores".

## Onde os dados ficam

Esta versão (GitHub Pages) salva os dados **só no navegador do aparelho** em que é usada. Nada é enviado para o GitHub nem para outro servidor. Outro aparelho ou outro navegador começa vazio.

Para ter os mesmos dados em mais de um aparelho, use **Baixar backup** num e **Restaurar backup** no outro.

## Backup

- **Baixar backup** (no fim da tela) gera `backup-trabalho-AAAA-MM-DD.json`.
- **Restaurar backup** lê esse arquivo e junta ao que já existe, sem apagar nada.

Este repositório é público: não envie arquivos de backup para cá.
