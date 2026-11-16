# Unidades systemd do servidor do Tecnomax Connect

Cópia das unidades em produção (16/11/2026): hbbs, hbbr e o túnel Cloudflare, rodando como o usuário de
sistema `tcconnect`, com tudo em `/opt/tecnomax-connect/` e nenhuma porta aberta (só o túnel).

- `tecnomax-connect-hbbr.service` traz os limites do relay (`TOTAL_BANDWIDTH=200`, `SINGLE_BANDWIDTH=20`,
  `LIMIT_SPEED=8`, em Mb/s de 1024×1024 bit/s, somando os dois sentidos), porque a chave pública vai dentro
  do instalador público e qualquer um pode usar o relay.
- `HOME=/opt/tecnomax-connect/dados` evita o aviso "Failed to store config" causado pelo `ProtectHome`.
