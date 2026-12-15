# Diagnóstico

## Agente e modelo
OpenCode (versão 1.18.35), modelo Big Pickle (OpenCode Zen). O diagnóstico foi feito no agente Plan (só análise, sem editar arquivos) e a correção foi aplicada no agente Build.

## Trecho do log entregue ao agente
```
=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
========================= 1 failed, 6 passed in 0.02s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente
A função `data_do_pedido` em `loja/relatorio.py` usava `datetime.fromtimestamp(criado_em)` sem fuso horário, então a data dependia do fuso da máquina que executa o código. Na minha máquina (UTC−3), o instante 2026-03-02 01:30 UTC vira 2026-03-01 22:30 e o teste passa. No runner do GitHub Actions, que roda em UTC, o mesmo instante cai em 2026-03-02 e o teste falha. Por isso a suíte passava localmente e falhava no CI.

## A causa estava certa?
Sim. Verifiquei rodando a suíte original localmente forçando outros fusos: com `TZ=UTC pytest` reproduzi exatamente a mesma falha do CI, e com `TZ=America/Fortaleza` ela passava. Depois da correção, a suíte passou com `TZ=UTC`, `TZ=Asia/Tokyo` e `TZ=America/Fortaleza`, e o run seguinte no GitHub Actions ficou verde nos três jobs. O próprio agente também verificou a hipótese antes de propor a correção, checando o fuso da máquina (`time.tzname`) e convertendo o timestamp do teste em diferentes fusos.

## Correção aplicada
- `loja/relatorio.py`: o fuso da loja foi fixado no código com `FUSO_LOJA = ZoneInfo("America/Fortaleza")` (fuso de Campina Grande/PB), e a conversão passou a ser `datetime.fromtimestamp(criado_em, tz=FUSO_LOJA)`. Assim o resultado não depende mais do fuso da máquina.
- `requirements.txt`: adicionado `tzdata`, para que a base de fusos IANA exista mesmo em sistemas que não a trazem (Windows, imagens Docker mínimas).
- `Dockerfile`: adicionado `RUN pip install --no-cache-dir -r requirements.txt`, para o `tzdata` estar presente também dentro da imagem.

A proposta do agente estava correta. Ele não sugeriu soluções de ambiente (como definir `TZ` no workflow) nem alterações em `tests/`, que eu teria recusado. Um ajuste foi meu: o agente sugeriu adicionar `tzdata` ao `requirements.txt`, mas observei que o `Dockerfile` não instalava essas dependências, então o pacote não chegaria à imagem. Pedi ao agente para incluir a instalação no `Dockerfile`.
