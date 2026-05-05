# KORX OS

**KORX OS** é um sistema operacional experimental, 100% brasileiro, criado por **Naamã Felipe**, desenvolvedor de 31 anos com uma paixão antiga por sistemas operacionais, kernels, memória, hardware e tudo aquilo que acontece abaixo da camada visível dos programas.

Este repositório existe para apresentar publicamente o projeto, registrar sua direção técnica e documentar a evolução do sistema com clareza.

KORX OS não é uma distribuição Linux, não é um tema visual e não é uma adaptação superficial de outro sistema. A proposta é construir um sistema operacional próprio, com kernel, boot, memória, drivers, userland e formato de executáveis caminhando na mesma direção.

## O Que Significa KORX

O nome **KORX** nasceu como uma forma curta de representar as ideias centrais do projeto:

- **K**ernel: o núcleo do sistema.
- **O**rganização: arquitetura interna limpa e documentada.
- **R**untime: o ambiente onde processos, memória e dispositivos ganham vida.
- **X**ecution: o caminho entre o boot e a execução real de programas.

KORX é um nome pensado para um sistema que busca controle, independência técnica e execução nativa.

## A Ideia

O projeto começou como um desafio pessoal: entender a máquina o suficiente para construir um sistema desde as primeiras etapas de boot até a execução de programas em userland.

Com o tempo, a ideia cresceu. KORX OS passou a ser uma tentativa séria de criar um sistema operacional brasileiro com identidade própria, decisões técnicas próprias e uma base forte o bastante para evoluir sem depender de atalhos.

O foco atual está nas fundações:

- boot UEFI e inicialização do kernel;
- gerenciamento de memória física e virtual;
- processos, syscalls e carregamento de programas;
- shell e userland inicial;
- ACPI, PCIe, MMIO, DMA e interrupções;
- base para drivers reais;
- infraestrutura de GPU/display;
- USB e entrada em hardware real.

O objetivo não é mostrar uma tela bonita cedo demais. O objetivo é construir o que precisa existir por baixo para que o sistema possa crescer de verdade.

## KEF: KORX Executable Format

Uma parte importante da visão do projeto é o **KEF**, o **KORX Executable Format**.

KEF é o formato próprio de executáveis planejado para o KORX OS. A ideia é que o sistema tenha uma forma nativa de descrever, validar, carregar e executar programas, sem ficar preso para sempre ao modelo de outro sistema.

A direção do KEF inclui:

- metadados nativos de executável;
- regras claras para o loader;
- integração com o modelo de processos do KORX;
- espaço para permissões, ABI, layout de memória e evolução futura;
- uma base para aplicações realmente nativas do sistema.

KEF representa uma parte importante da identidade do KORX: o sistema não deve apenas iniciar. Ele deve, com o tempo, executar software no seu próprio formato.

## Sobre O Criador

KORX OS foi iniciado por **Naamã Felipe**, brasileiro, 31 anos.

O projeto nasceu de uma curiosidade persistente sobre como sistemas operacionais funcionam por dentro: como o boot acontece, como a memória é organizada, como o kernel conversa com o hardware, como processos são isolados e como tudo isso vira uma experiência utilizável.

Essa curiosidade virou um projeto de longo prazo. KORX OS é, ao mesmo tempo, estudo, engenharia, pesquisa prática e construção real.

## Estado Atual

KORX OS está em desenvolvimento ativo.

Algumas partes já rodam em ambiente emulado. Outras estão sendo testadas em hardware real. Muitas áreas ainda mudam com frequência, porque o projeto está em uma fase de fundação.

Em desenvolvimento de sistema operacional, progresso nem sempre aparece como uma nova tela ou um novo aplicativo. Muitas vezes, uma pequena linha funcionando em hardware real representa semanas de trabalho em memória, bootloader, driver, interrupção ou DMA.

Esse é o tipo de progresso que o KORX OS valoriza.

## Princípios Do Projeto

- Construir base nativa, não gambiarras temporárias.
- Priorizar arquitetura, documentação e testes.
- Levar hardware real a sério, não apenas o emulador.
- Tratar memória, drivers e executáveis como partes centrais do sistema.
- Evoluir por fases, com cada etapa ficando compreensível para quem vier depois.
- Manter visível a identidade brasileira do projeto.

## Roteiro Geral

Algumas frentes importantes do projeto:

- fortalecer o gerenciamento de memória;
- estabilizar processos, syscalls e ABI;
- desenvolver o KEF e seu loader;
- evoluir o modelo de drivers;
- implementar USB input e armazenamento;
- expandir suporte PCIe;
- amadurecer a base gráfica;
- preparar drivers nativos no futuro;
- documentar o sistema para colaboradores e interessados.

## Aviso

KORX OS ainda não é um sistema pronto para uso diário. É um projeto experimental, técnico e em construção.

O repositório será atualizado conforme novas etapas forem documentadas e consolidadas.

## Licença

A licença será definida conforme o projeto amadurecer.

