# Changelog

## 3.0.0 - primeira versão definitiva

- Fim da fase beta.
- Novo comando `--diagnostico`: mostra as ferramentas instaladas, a interface, o estado dos serviços de rede e a saída do nmcli, do iwctl e do iw. Salva um arquivo. Não mostra senhas.
- Anúncios SSDP e mDNS na descoberta, no detalhe e na ficha.
- Perfis de varredura: completo e rápido (menu 8).
- Relatórios em txt, html, json, csv e XML do nmap (menu 5).
- Comparação com a última varredura da mesma faixa: aparelhos novos (+) e aparelhos que sumiram (-).
- Registro de autorizações e varreduras em `registro.jsonl`.
- Histórico e inventários salvos (menu 9).
- Wi-Fi: nmcli, iwd e iw, com o motivo de cada tentativa quando nenhuma funciona. Análise de canais quando o gerenciador informa o canal.
- DNS da conexão atual testado na porta 53.
- Aviso para faixas grandes.
- Saída que não quebra em terminais sem UTF-8.
- 22 testes automatizados.
- PKGBUILD para Arch e CachyOS (ainda não testado com makepkg).

## Fase beta (2.x e 1.x)

- 2.5: anúncios SSDP e mDNS, perfis, relatórios em html, json e csv, comparação, registro e testes.
- 2.4: nome Nmag.
- 2.3: nome Pingomago.
- 2.2: NetBIOS no modo nmap, aviso para redes grandes, aviso de sem root e diagnóstico do iwd.
- 2.1: leitura de redes Wi-Fi pelo iwd.
- 2.0: motor nmap para descoberta, portas, versões e SO.
- 1.x: primeira versão, com varredura nativa.
