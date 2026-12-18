<h1 align="center"> Simulador SO com Interface Visual (WPF) </h1>

<p align="center">
  Este projeto implementa um <strong>Simulador de Sistema Operacional</strong> com interface gráfica desenvolvida em <strong>C# e WPF</strong>, permitindo visualizar de forma interativa o funcionamento dos principais módulos de um SO.
</p>

<p align="center">
  <a href="README.md">🇺🇸 Read in English</a>
</p>

> ⚠️ **IMPORTANTE:**  
> Essa versão contém uma interface visual. Para que os processos carreguem e atualizem corretamente:
> - **Carregue o arquivo TXT duas vezes** pelo menu **Arquivo → Carregar Workload**.
> - Para visualizar novos processos criados, vá em **Simulação → Executar Ciclo**. Somente após executar um ciclo o novo processo aparecerá corretamente no **Escalonador**, **Memória** e no **Relatório Final**.
> - O projeto **não permite a criação de threads**, apenas processos.

---

## Sobre o Projeto

Este projeto implementa um **Simulador de Sistema Operacional** com interface gráfica desenvolvida em **WPF**, permitindo visualizar de forma interativa o funcionamento dos principais módulos de um SO:

- Gerenciamento de processos
- Visualização de threads
- Escalonamento
- Memória
- Dispositivos de Entrada/Saída
- Sistema de Arquivos
- Métricas detalhadas e relatório final

A solução é dividida em dois componentes principais:

- **SimuladorSOInterface** – Interface gráfica WPF
- **SimuladorSOLogica** – Núcleo do sistema operacional

---

## Estrutura da Solução

**SimuladorSOInterface**  
Interface visual desenvolvida em **WPF**.

**SimuladorSOLogica**  
Contém toda a lógica do simulador — o “núcleo do SO”. Cada diretório representa um módulo real de um sistema operacional:
- **Processos** – ciclo de vida dos processos
- **Threads** – estruturas internas
- **Escalonamento** – FCFS, Round Robin, Prioridades
- **Memória** – páginas, molduras, TLB, políticas de alocação
- **Entrada/Saída** – dispositivos simulados
- **Sistema de Arquivos** – diretórios e blocos
- **Métricas** – cálculo e geração de relatório final

---

## Como Usar

1. Inicie o programa.
2. Vá em **Arquivo → Carregar Configuração**.  
   ⚠️ **Carregue o arquivo TXT duas vezes.**
3. Execute um ciclo da simulação pelo menu **Simulação → Executar Ciclo**.
4. Observe as abas:
   - Processos
   - Escalonador
   - Memória
   - Entrada/Saída
   - Sistema de Arquivos
5. Gere o relatório final pelo menu **Métricas → Gerar Relatório**.

---

## Imagens da Aplicação

A pasta `SimuladorFinal` contém **5 imagens** e **3 GIFs** demonstrando a execução e as telas do simulador.

![Tela principal do simulador](SimuladorFinal/img1.png)  
*Figura 1 — Tela principal do simulador.*

![Opção arquivo](SimuladorFinal/img2.png)  
*Figura 2 — Carregando o arquivo texto.*

![Simulação](SimuladorFinal/img3.png)  
*Figura 3 — Executar ciclo para analisar um novo processo criado - processo 14.*

![Configurações](SimuladorFinal/img4.png)  
*Figura 4 — Configurações do simulador.*

![Métricas](SimuladorFinal/img3.png)  
*Figura 5 — Gerando relatório.*

### Animações (GIFs)

![Execução passo-a-passo](SimuladorFinal/Gif11.gif)  
*GIF 1 — Carregando o arquivo texto.*

![Gerenciando um processo](SimuladorFinal/Gif12.gif)  
*GIF 2 — Adicionando e gerenciando um novo processo.*

![Relatório](SimuladorFinal/Gif13.gif)  
*GIF 3 — Gerando relatório.*

---

## Objetivo do Projeto

Este simulador foi desenvolvido com os seguintes objetivos:

- Demonstrar de forma didática e visual como funciona o interior de um Sistema Operacional.
- Implementar uma arquitetura modular semelhante a sistemas reais.
- Permitir experimentação e estudos de algoritmos de escalonamento, memória e E/S.
- Facilitar o aprendizado através de menus e simulação interativa.

---

## Tecnologias Utilizadas

- **Linguagem:** C#
- **Interface Gráfica:** WPF (.NET)
- **Paradigma:** Programação Orientada a Objetos (POO)
- **Arquitetura:** Solução modular em múltiplos projetos

---

## Como Executar

### Pré-requisitos
- [.NET SDK](https://dotnet.microsoft.com/download) instalado
- [Visual Studio](https://visualstudio.microsoft.com/) (recomendado para aplicações WPF no Windows)

### Passos
1. Clone o repositório:
   ```bash
   git clone [https://github.com/CarolineGrizante/SimuladorSO_Final.git](https://github.com/CarolineGrizante/SimuladorSO_Final.git)
   ```
2. Entre na pasta do projeto:
   ```bash
   cd SimuladorSO_Final
   ```
3. Abra o arquivo `.sln` no **Visual Studio** e pressione `F5` para compilar e executar o projeto.
   *(Certifique-se de que o projeto `SimuladorSOInterface` está definido como Startup Project no Gerenciador de Soluções.)*

---

## 📄 Licença

Este projeto é de código aberto e está disponível sob a [Licença MIT](LICENSE).
