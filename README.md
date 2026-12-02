# Painel de monitoramento

**Acesse o painel:** https://marcusbacelar.github.io/nexusguard-dashboard/

Projeto principal: NexusGuard (repositório privado da organização CAMPUSCEUB).

Painel web do NexusGuard. Mostra em tempo real as métricas enviadas pelos agentes coletores.

## Como abrir

Abra o arquivo `index.html` no navegador. Ele não precisa de build, servidor ou dependências externas.

O painel tem dois modos:

- **Modo demo** (padrão): quatro agentes simulados enviam métricas a cada 1 s. Os picos de CPU e as quedas de conexão acontecem sozinhos, para demonstrar os alertas e a detecção de máquinas offline.
- **Servidor**: conecta por WebSocket ao servidor de ingestão na URL informada, por exemplo `ws://localhost:8080/ws`. Também dá para abrir direto nesse modo com `index.html?ws=ws://localhost:8080/ws`.

## Funcionalidades

- Lista de máquinas monitoradas, com status online/offline (offline após 5 s sem mensagens)
- Indicadores de CPU, memória, disco e rede da máquina selecionada
- Gráficos em tempo real com janela de 1, 5 ou 10 minutos
- Top 5 processos por uso de CPU
- Motor de alertas com janela deslizante: dispara quando a média de CPU passa do limite configurado na janela escolhida e avisa quando normaliza

## Formato da mensagem

Cada agente envia um objeto JSON por segundo. O painel aceita um objeto por mensagem ou um array de objetos.

```json
{
  "host": "srv-web-01",
  "ts": 1733160000000,
  "cpu": { "total": 42.1, "load": [1.21, 0.98, 0.75] },
  "mem": { "total_mb": 16384, "used_mb": 9120, "swap_used_mb": 128 },
  "disk": { "used_pct": 61.2, "read_iops": 120, "write_iops": 85 },
  "net": { "rx_kbps": 340.5, "tx_kbps": 118.2, "errors": 0 },
  "procs": [{ "name": "nginx", "cpu": 12.3, "mem_mb": 210 }]
}
```

| Campo | Descrição |
|---|---|
| `host` | Identificador da máquina (obrigatório) |
| `ts` | Timestamp em milissegundos (se ausente, usa a hora de chegada) |
| `cpu.total` | Uso total de CPU em % (obrigatório) |
| `cpu.load` | Load average de 1, 5 e 15 min |
| `mem` | Memória total, em uso e swap, em MB |
| `disk` | Espaço usado em % e IOPS de leitura e escrita |
| `net` | Taxa recebida e enviada em KB/s e contagem de erros |
| `procs` | Processos com maior consumo (o painel mostra os 5 maiores por CPU) |

Esse formato é o contrato entre o agente, o servidor de ingestão e o painel.
