# Rede de uma empresa com quatro edifícios

Do cabo na parede à página web: a rede completa de uma empresa fictícia de flores, a Albiafrica, com quatro edifícios, cinco departamentos, servidores próprios e ligação à Internet. Foi projetada e simulada em Cisco Packet Tracer.

![Topologia da rede da empresa](imagens/topologia.png)

## O que a rede faz

- **Liga tudo a tudo.** Um computador do edifício 3 abre o site da empresa, alojado no edifício 1, em cinco saltos. À Internet chega em sete.
- **Dá endereços sozinha.** Cada departamento tem o seu serviço DHCP. Só os servidores, os routers e o PC do administrador têm endereço fixo.
- **Tem serviços próprios.** DNS, página web, e-mail, imagens (MEDIA) e TFTP.
- **Protege-se.** Listas de acesso controlam quem fala com quem, como se vê mais abaixo.

![Página da empresa aberta num computador da rede](imagens/site-albiafrica.png)

## Endereços

A gama pública atribuída foi 102.57.0.0/20. Cada departamento ficou com uma sub-rede /25, com espaço para 126 equipamentos:

| Sub-rede | Departamento | Edifício |
|---|---|---|
| 102.57.0.0/25 | Administração | 1 |
| 102.57.0.128/25 | Marketing | 2 |
| 102.57.1.0/25 | Logística | 3 |
| 102.57.1.128/25 | Produção | 3 |
| 102.57.2.0/25 | Vendas | 4 |
| 102.57.2.128/25 | Servidores | 1 |

As ligações entre routers usam endereços privados: cinco sub-redes /29 dentro de 10.0.0.0/8.

Os routers aprendem os caminhos uns dos outros com o protocolo RIPv2, e a saída para a Internet é anunciada a todos por essa via.

## Segurança

As listas de acesso (ACL) aplicam estas regras:

- Só o PC do administrador pode gerir os routers à distância.
- O edifício 4 não tem acesso à Internet.
- Os outros edifícios só usam a Internet para páginas web e *ping*.
- De fora só se chega aos servidores DNS, web e de e-mail, ou a respostas a pedidos feitos de dentro.

## Abrir a simulação

São precisos os dois ficheiros, porque a rede foi dividida pelos dois elementos do grupo:

| Ficheiro | Conteúdo |
|---|---|
| [`simulacao/edificios-1-e-2.pkt`](simulacao/edificios-1-e-2.pkt) | Edifícios 1 e 2, servidores e ligação à Internet |
| [`simulacao/edificios-3-e-4.pkt`](simulacao/edificios-3-e-4.pkt) | Edifícios 3 e 4 |

Abrem no Cisco Packet Tracer 8.2.2 ou mais recente. As duas metades ligam-se por uma nuvem *multiuser*, que tem de ser ativada nos dois lados.

As palavras-passe dos equipamentos são simples e só servem para esta simulação. Numa rede real seriam fortes, e o acesso remoto usaria SSH em vez de Telnet.

## Relatório e enunciados

- [Relatório da parte 2](relatorio/relatorio-parte-2.pdf), com as tabelas de encaminhamento e os testes
- [Enunciado da parte 1](docs/enunciado-parte-1.pdf): edifícios, cablagem e equipamentos
- [Enunciado da parte 2](docs/enunciado-parte-2.pdf): endereços, encaminhamento, serviços e segurança

## Contexto

Projeto de Redes de Comunicação de Dados I, da Licenciatura em Engenharia Eletrotécnica e das Telecomunicações da Escola Superior de Tecnologia de Castelo Branco, 2025/2026. Os enunciados são do docente Hugo Marques e estão aqui com autorização.

Autores: Echarme Kaya (edifícios 1 e 2) e Daizi Edwinka Asse (edifícios 3 e 4).
