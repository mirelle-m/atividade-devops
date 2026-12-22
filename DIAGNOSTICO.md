# Diagnóstico

## Agente e modelo

Claude Code, modelo Claude Sonnet 5.6

## Trecho do log entregue ao agente

```
pytest
  shell: /usr/bin/bash -e {0}
  env:
    pythonLocation: /opt/hostedtoolcache/Python/3.12.16/x64
    PKG_CONFIG_PATH: /opt/hostedtoolcache/Python/3.12.16/x64/lib/pkgconfig
    Python_ROOT_DIR: /opt/hostedtoolcache/Python/3.12.16/x64
    Python2_ROOT_DIR: /opt/hostedtoolcache/Python/3.12.16/x64
    Python3_ROOT_DIR: /opt/hostedtoolcache/Python/3.12.16/x64
    LD_LIBRARY_PATH: /opt/hostedtoolcache/Python/3.12.16/x64/lib
============================= test session starts ==============================
platform linux -- Python 3.12.16, pytest-9.2.0, pluggy-1.7.0
rootdir: /home/runner/work/atividade-devops/atividade-devops
configfile: pyproject.toml
testpaths: tests
collected 7 items

tests/test_descontos.py ....                                             [ 57%]
tests/test_relatorio.py .F.                                              [100%]

=================================== FAILURES ===================================
________________ test_pedido_feito_a_noite_conta_no_dia_da_loja ________________

    def test_pedido_feito_a_noite_conta_no_dia_da_loja():
        # Pedido feito às 22h30 do dia 1º de março no horário da loja.
        pedidos = [{"criado_em": instante(2026, 3, 2, 1, 30), "valor_centavos": 4990}]
>       assert vendas_por_dia(pedidos) == {"2026-03-01": 4990}
E       AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}
E
E         Left contains 1 more item:
E         {'2026-03-02': 4990}
E         Right contains 1 more item:
E         {'2026-03-01': 4990}
E
E         Full diff: (-: missing in left side, +: extra in left side)
E           {
E         -     '2026-03-01': 4990,
E         ?               ^
E         +     '2026-03-02': 4990,
E         ?               ^
E           }

tests/test_relatorio.py:22: AssertionError
=========================== short test summary info ============================
FAILED tests/test_relatorio.py::test_pedido_feito_a_noite_conta_no_dia_da_loja - AssertionError: assert {'2026-03-02': 4990} == {'2026-03-01': 4990}

  Left contains 1 more item:
  {'2026-03-02': 4990}
  Right contains 1 more item:
  {'2026-03-01': 4990}

  Full diff: (-: missing in left side, +: extra in left side)
    {
  -     '2026-03-01': 4990,
  ?               ^
  +     '2026-03-02': 4990,
  ?               ^
    }
========================= 1 failed, 6 passed in 0.03s ==========================
Error: Process completed with exit code 1.
```

## Causa apontada pelo agente

A causa foi o fuso horário. A função data_do_pedido, em loja/relatorio.py, convertia o instante do pedido em data usando o fuso da máquina onde o código rodava, e não o da loja. O pedido do teste foi feito em 01/03 às 22:30 em Campina Grande, que corresponde a 02/03 às 01:30 em UTC. Como o runner do GitHub usa UTC, o código o contava em 02/03, e o teste esperava 01/03.

## A causa estava certa?

Sim. Pedi ao agente que explicasse como verificou. Ele reproduziu a falha no código original com `TZ=UTC pytest`, que simula o fuso do runner, e o mesmo teste do log falhou. Depois da correção, os 7 testes passaram em UTC, Fortaleza e Tóquio, e o `ruff check .` também passou. A variável `TZ` serviu só para o teste e não foi colocada no `ci.yml` nem no `Dockerfile`.

## Correção aplicada

Em `loja/relatorio.py`, a conversão da data passou a usar o fuso da loja (`America/Fortaleza`). No `requirements.txt`, adicionei `tzdata` para Windows. Não defini `TZ` no `ci.yml` nem no `Dockerfile`: o run ficaria verde, mas o código continuaria errado em outras máquinas.
