# Nmag

Ferramenta de terminal para levantar informações de redes locais, com autorização: dispositivos ativos, portas, serviços, versões, sistema operacional provável, aparelhos que se anunciam na rede (SSDP e mDNS), dados da rede Wi-Fi conectada e relatórios.

Versão 3.0.0.

## Requisitos

- Linux com Python 3.8 ou superior. Não usa bibliotecas externas.
- iproute2 (comando `ip`) e iputils (comando `ping`), presentes na maioria das distribuições.
- nmap, recomendado. Sem ele, a varredura nativa faz bem menos: sem SO, sem versões reais e com 42 portas. No CachyOS ou Arch: `sudo pacman -S nmap`.
- Para a lista de redes Wi-Fi: NetworkManager (`nmcli`), iwd (`iwctl`) ou `iw`.
- Para detecção de SO e varredura SYN: sudo, usado somente quando você autorizar.

## Instalação

    unzip nmag-v3.0.zip
    cd nmag-v3.0
    bash install.sh

O comando é `nmag`. No fish, se o install.sh pedir: `fish_add_path ~/.local/bin`.

Para instalar pelo pacman (CachyOS ou Arch), na pasta do pacote rode `makepkg -si`.

## Uso

    nmag

Opções do menu:

- 1: descoberta de dispositivos, com anúncios SSDP e mDNS. Pede autorização.
- 2: detalhe de um host: portas, serviços, versões e SO. Pede autorização.
- 3: conexão atual: interface, IP, gateway, DNS (com teste da porta 53), DHCP e latência.
- 4: redes Wi-Fi visíveis, com nova varredura e análise dos canais, quando o gerenciador informa o canal.
- 5: relatório em `~/nmag-relatorios/relatorio-<data>/`: relatorio.txt, relatorio.html, relatorio.json, dispositivos.csv e o XML do nmap. Pede autorização.
- 6: troca o alvo: CIDR (`192.168.1.0/24`), IP, intervalo (`192.168.1.10-50`) ou nome de host, até 1024 endereços.
- 7: ficha completa da rede conectada: Wi-Fi, IP, roteador e dispositivos. Pede autorização.
- 8: perfil de varredura. Completo: 1000 portas, com SO quando houver root. Rápido: 100 portas, sem SO.
- 9: histórico: ações registradas e inventários salvos.

Outros comandos:

    nmag --logo
    nmag --ajuda
    nmag --versao
    nmag --diagnostico

## Diagnóstico

Se algo falhar, rode `nmag --diagnostico`. Ele mostra as ferramentas instaladas, a interface, o estado dos serviços de rede e a saída crua do nmcli, do iwctl e do iw. Não mostra senhas. O arquivo fica em `~/nmag-relatorios/diagnostico-<data>.txt`.

## Comparação e registro

Cada inventário fica salvo em `~/nmag-relatorios/ultima-<código>.json`. Na próxima varredura da mesma faixa, a ferramenta mostra o que apareceu (+) e o que sumiu (-).

Cada autorização e cada varredura entram em `~/nmag-relatorios/registro.jsonl`, com data, usuário, alvo, ação e perfil.

## Testes

    python3 -m unittest discover -s tests -v

## Privilégios

Detecção de SO, varredura SYN e algumas varreduras de Wi-Fi exigem root. Quando precisar, a ferramenta pergunta se pode usar sudo. Sem root, o nmap só enxerga o MAC de quem já está no cache ARP, e a ferramenta avisa disso.

## Uso responsável

Use somente em redes que você administra ou em que tem autorização expressa. Antes de qualquer varredura que envia pacotes aos dispositivos, a ferramenta pede essa confirmação e registra a autorização. Só varre faixas privadas (10.x, 172.16-31.x, 192.168.x e 100.64/10).

Não tenta invadir redes, não quebra senhas e não se conecta a redes. Não coleta nem exibe senhas de Wi-Fi. Não usa scripts de exploração do nmap. Acessar redes ou dispositivos sem autorização pode ser crime.

## Limitações conhecidas

- Com iwd, a lista de redes Wi-Fi não traz canal nem BSSID.
- A detecção de SO é uma estimativa do nmap. A precisão mostrada é a confiança dele na assinatura, não uma garantia.
- Sem root, o MAC só aparece para quem já está no cache ARP.
- Os anúncios SSDP e mDNS só aparecem se a rede permitir multicast.
- Na varredura nativa (sem nmap), não há detecção de SO nem versões reais.
- Validada em Linux de teste, com nmap 7.94, usuário comum e root, e com imitações de nmcli, iwctl e iw. Ainda não validada numa placa Wi-Fi real. Se a opção 4 falhar no seu equipamento, o `--diagnostico` mostra o motivo.

## Histórico de versões

Veja o arquivo CHANGELOG.md.

## Remoção

    rm ~/.local/bin/nmag

Se você instalou versões antigas com outros nomes: `rm ~/.local/bin/pingomago ~/.local/bin/pingoscopio`.
