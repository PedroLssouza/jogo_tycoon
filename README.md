# 🚀 PROJECT TYCOON — Simulador de Gestão de Software House

[![Status](https://img.shields.io/badge/Status-FINALIZADO%20v1.0-22c55e?style=for-the-badge&logo=checkmarx&logoColor=white)](https://github.com/PedroLssouza/jogo_tycoon)
[![React](https://img.shields.io/badge/React-18.3-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-8-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-3.4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)](https://tailwindcss.com/)

> ✅ **VERSÃO FINALIZADA (v1.0.0)**  
> Simulador completo de gestão de Software House em **Pixel Art**, jogável de ponta a ponta — da fundação da startup até o **Exit milionário de R$ 10 milhões** (ou a falência).

---

## 🎮 Sobre o Jogo

**PROJECT TYCOON** é um simulador de estratégia e gerenciamento empresarial focado no universo de empresas de desenvolvimento de software.

O jogador assume o papel do fundador de uma startup de tecnologia em estágio inicial, com capital limitado e uma equipe enxuta. O objetivo final é escalar a operação, entregar projetos com qualidade, manter a saúde financeira e mental da equipe, atingir **R$ 1.000.000 em faturamento** e concretizar a venda da empresa por **R$ 10.000.000**.

---

## 🏛️ Os 5 Pilares Fundamentais

Todas as decisões tomadas pelo jogador impactam diretamente a empresa através de 5 pilares interconectados:

```
                  ┌────────────────────────┐
                  │    1. ESTRATÉGIA       │
                  │ Posicionamento & Foco  │
                  └───────────┬────────────┘
                              │
     ┌────────────────────────┼────────────────────────┐
     ▼                        ▼                        ▼
┌──────────────┐      ┌──────────────┐      ┌──────────────┐
│ 2. PROJETOS  │      │  3. PESSOAS  │      │ 4. FINANÇAS  │
│ Kanban &     │      │ Recrutamento │      │ Fluxo de     │
│ Entregas     │      │ & Bem-estar  │      │ Caixa & Burn │
└──────────────┘      └──────────────┘      └──────────────┘
                              │
                              ▼
                  ┌────────────────────────┐
                  │      5. QUALIDADE      │
                  │ Reputação & Excelência │
                  └────────────────────────┘
```

1. **Estratégia:** Escolha de contratos, negociação de prazos e expansão de infraestrutura e novos andares.
2. **Projetos:** Gestão de backlog, dependências entre tarefas e fluxo no quadro Kanban.
3. **Pessoas:** Contratação de especialistas, controle de energia, prevenção de *burnout* e retenção de talentos.
4. **Finanças:** Controle de fluxo de caixa, salários, empréstimo bancário, renda passiva de servidores e risco de falência.
5. **Qualidade:** Qualidade técnica do código, cumprimento de prazos, bônus de entrega e reputação no mercado.

---

## 🖥️ Estilo Visual & Áudio

- **Pixel Art Interativa:** Escritório vivo com personagens animados, cenas dedicadas (menu, contratação, negociação, vitória e eventos) e interface retrô estilizada.
- **Elevador & Andares:** Navegação visual entre o andar principal, o **2º andar (Equipe)** e o **3º andar (Data Center / Servidores)**.
- **Trilha Sonora & SFX:** Músicas e efeitos sonoros sintetizados diretamente no navegador, com controles de áudio integrados.

---

## 🕹️ Funcionalidades Implementadas

### 1. Menu Principal & Dificuldades
- Criação da empresa e definição do nome do fundador.
- Três níveis de dificuldade:
  - **Fácil:** Caixa inicial de R$ 32.000, menor custo diário e maior produtividade.
  - **Normal:** Caixa inicial de R$ 24.000 e economia balanceada.
  - **Difícil:** Caixa inicial de R$ 18.000, custos elevados e menor produtividade base.
- Salvamento automático e contínuo no `localStorage` do navegador.

### 2. Sistema de Contratos, Setores & Negociação
- **Contrato Inicial:** *Sistema de Vendas* (Varejo — referência de R$ 30.000 e 45 dias) para iniciar a operação.
- **5 Setores de Mercado:** **Varejo**, **Delivery**, **Educação (EAD)**, **Finanças (Fintech)** e **Saúde (Telemedicina)**, com contratos gerados proceduralmente que evoluem conforme a reputação e o número de entregas.
- **Negociação Completa:** Ajuste de valor e prazo, recusa contextual (valor, prazo ou ambos) e possibilidade de contraproposta/renegociação.
- **Bônus & Penalidades:** Multa diária por atraso e bônus por entrega antecipada ou qualidade técnica acima do mínimo exigido.

### 3. Quadro Kanban & Execução de Projetos
- Fluxo em 4 colunas: **A Fazer**, **Em Andamento**, **Validação (QA)** e **Concluído**.
- **Dependências Reais:** Tarefas de front-end, integração e QA respeitam pré-requisitos técnicos do projeto.
- **Progresso Calculado:** Evolução diária baseada na complexidade da tarefa, especialidade do profissional alocado, energia, nível do escritório e bônus de **Turbo**.

### 4. Gestão de Equipe, Energia & Burnout
- **7 Cargos Especializados:** Designer UI/UX, Front-end, Back-end, Full Stack, QA, Gerente de Projetos (PM) e DevOps.
- **Energia & Saúde Mental:** Durante um projeto ativo, a energia não se recupera automaticamente de um dia para o outro. Zerar a energia duas vezes no mesmo projeto leva o profissional ao **Burnout**, exigindo sessões de tratamento psicológico para voltar ao trabalho.
- **Satisfação & Retenção:** Profissionais exaustos ou muito insatisfeitos podem pedir demissão.
- **Bem-estar:** Contratação de **Psicóloga** (reduz desgaste e trata burnout) e construção da **Sala de Jogos e Descanso** (acelera recuperação de energia).

### 5. Expansão do Escritório & Data Center
- **3 Níveis de Escritório:**
  - *Escritório inicial* (4 mesas)
  - *Escritório ampliado* (6 mesas)
  - *Sede tech* (8 mesas)
- **Andares Extras via Elevador:**
  - **2º andar · Equipe:** Amplia a capacidade em +8 mesas para escalar o time.
  - **3º andar · Servidores:** Libera 8 racks de data center para alugar a clientes externos, gerando receita diária passiva.

### 6. Minigame de Malware, Coringa Claude & Tutor
- **Combate a Malwares:** Minigame arcade com perguntas técnicas para enfrentar **Worm**, **Trojan**, **Ransomware** e **Botnet**.
- **Recompensas:** Ao vencer, o jogador ganha **Placas de Vídeo (GPUs)** e pode desbloquear o **Coringa Claude**, um desenvolvedor especial de apoio.
- **Tutor & Modo Turbo:** Alimentar o Tutor com placas de vídeo ativa o modo **Turbo**, aumentando o rendimento da equipe e reduzindo o desgaste diário.

### 7. Finanças, Eventos Aleatórios & Conquistas
- **Empréstimo & Falência:** Opção de empréstimo bancário (R$ 20.000 recebidos, R$ 24.000 a quitar em 30 dias). Permanecer **15 dias seguidos** com saldo negativo resulta em falência (*Game Over*).
- **9 Eventos Aleatórios:** Queda de servidor, mudança de escopo, gripe no escritório, promoção de placas de vídeo, hackathon, cafeteira quebrada, post viral, bug em produção e investidor-anjo.
- **16 Conquistas:** Metas desbloqueáveis cobrindo entregas, qualidade perfeita, vitórias sem dano no minigame, expansão do prédio, data center lotado, reputação e o *Exit milionário*.

---

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Descrição |
|---|---|
| **[React 18.3](https://react.dev/)** | Biblioteca para construção da interface baseada em componentes. |
| **[TypeScript 5.5](https://www.typescriptlang.org/)** | Tipagem estática para segurança nos sistemas e estado do jogo. |
| **[Vite 8](https://vitejs.dev/)** | Bundler rápido para desenvolvimento e build de produção. |
| **[Tailwind CSS 3.4](https://tailwindcss.com/)** | Estilização utilitária combinada com CSS customizado em Pixel Art. |
| **[Zustand 4.5](https://github.com/pmndrs/zustand)** | Gerenciamento de estado da aplicação. |
| **LocalStorage + Web Audio API** | Persistência local do progresso e síntese de música e efeitos sonoros. |

---

## 💻 Como rodar o jogo localmente

Você precisa ter o [Node.js](https://nodejs.org/) 20+ e o Git instalados.

1. Clone o repositório:

   ```bash
   git clone https://github.com/PedroLssouza/jogo_tycoon.git
   cd jogo_tycoon
   ```

2. Instale as dependências:

   ```bash
   npm ci
   ```

3. Inicie o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

4. Abra no navegador o endereço exibido no terminal (normalmente `http://localhost:5173`).

O progresso da partida é salvo automaticamente no navegador através do `localStorage`.

### Scripts úteis

```bash
npm run typecheck # Verifica os tipos TypeScript
npm run build     # Gera a build de produção
npm run preview   # Visualiza a build de produção localmente
```

---

## 📄 Licença & Autoria

Desenvolvido por **[Pedro Luís dos Santos Souza](https://github.com/PedroLssouza)**, **[Albert Dumont Silva Freitas](https://github.com/AlbertFreitas)** e **[João Lucas Silva da Silva](https://github.com/joaolucassilvadev)**.  
Distribuído sob a licença MIT.
