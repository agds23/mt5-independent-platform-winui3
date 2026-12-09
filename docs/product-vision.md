# Documento de Visão do Produto

**Produto:** MT5 Independent Platform - WinUI 3  
**Versão do documento:** 0.1  
**Estado:** Rascunho — aguardando revisão e aprovação  
**Data:** 9 de dezembro de 2026

## 1. Propósito deste documento

Registrar a visão inicial do produto a partir das conversas de ideação. Este texto não é uma especificação fechada nem autoriza decisões técnicas ou de escopo que ainda não foram discutidas. Distingue intenções, possibilidades e questões pendentes.

## 2. Visão inicial

Conceber uma plataforma de negociação com experiência de uso própria, voltada inicialmente à operação manual e à organização do ambiente de trabalho, com interface moderna para Windows baseada em WinUI 3 e integração com o MetaTrader 5.

O MT5 poderá fornecer serviços e infraestrutura de negociação em uma etapa inicial, enquanto a nova plataforma oferece uma experiência independente de interação. O grau de independência técnica futura permanece em aberto.

## 3. Problema e oportunidade

A motivação é explorar uma experiência de operação e organização mais flexível do que aquela disponível diretamente no ambiente de trabalho atual, especialmente para distribuir ferramentas, instrumentos e janelas em múltiplos monitores.

Há também um objetivo metodológico: aprender e aplicar etapas profissionais de concepção, descoberta, definição, design, validação e desenvolvimento, criando documentação suficientemente clara para orientar futuramente diferentes agentes de inteligência artificial.

Essas oportunidades são hipóteses iniciais; ainda não foram validadas por pesquisa formal.

## 4. Público inicial

O próprio idealizador do produto, como operador e especialista nas necessidades práticas de uso, é a referência inicial para a descoberta. Não há definição aprovada sobre distribuição comercial, público externo ou modelos de negócio.

## 5. Capacidades e direções discutidas

### 5.1. Ambiente de trabalho e janelas

- Ferramentas independentes em janelas distintas, inclusive múltiplas instâncias de uma mesma ferramenta.
- Possibilidade de diferentes instrumentos e abas em janelas.
- Posicionamento flexível em vários monitores.
- Grupos opcionais de sincronização entre ferramentas ou janelas.
- Recursos para localizar e trazer à frente janelas ocultas, minimizadas ou cobertas por outros aplicativos.

A forma exata de cada interação ainda será definida em UX e requisitos.

### 5.2. Sessões e espaços de trabalho

- Restaurar automaticamente o último estado da sessão, mesmo sem um espaço de trabalho nomeado.
- Permitir espaços de trabalho nomeados, com operações de salvar, carregar, atualizar, salvar como cópia, listar e excluir.
- Distinguir o estado atual da sessão da versão armazenada de um espaço de trabalho nomeado, evitando modificações silenciosas no modelo salvo.

### 5.3. Integração com o MT5

A comunicação com o MetaTrader 5 deve ser confiável e de baixa latência. Ainda não foi selecionada a tecnologia ou arquitetura de integração.

Um relatório técnico futuro poderá consolidar experimentos do projeto anterior, incluindo alternativas de comunicação, desempenho, limitações e comportamento no Strategy Tester. Não se deve presumir que resultados anteriores já estejam documentados ou validados neste projeto.

### 5.4. Gestão de risco e disciplina operacional

Há interesse em alertas operacionais fortes, possivelmente sonoros e progressivos. Tipos, gatilhos, níveis de prioridade e interface ainda precisam ser descobertos.

Bloqueios rígidos de operação não são prioridade inicial, especialmente porque o MT5 pode continuar acessível diretamente.

## 6. Possibilidades futuras, sem compromisso de escopo

- Biblioteca de estratégias e gerenciamento de estratégias.
- Identificação de confluências e, eventualmente, execução automatizada.
- Análises estatísticas e recursos de inteligência artificial.
- Diário inteligente de operações e análise de desempenho.
- Gráficos de candles na própria plataforma.

Esses itens não compõem automaticamente a primeira entrega. A localização da lógica de estratégias — na nova plataforma, em componentes MQL5 ou em combinação — permanece indefinida.

## 7. Princípios de trabalho propostos

- Decidir progressivamente, registrando premissas e justificativas.
- Separar visão de produto, requisitos, protótipos e decisões de arquitetura.
- Validar incertezas técnicas com pesquisas e provas de conceito antes de assumir soluções.
- Manter histórico das revisões no Git; usar aprovação explícita para estabelecer versões de referência.
- Escrever documentação clara, acessível e utilizável por humanos e por agentes de IA.
- Evitar criar uma estrutura de pastas ou um processo burocrático antes de haver necessidade concreta.

## 8. Questões em aberto

1. Quais fluxos de operação manual têm maior valor para a primeira versão?
2. Quais ferramentas e janelas precisam existir inicialmente?
3. Como funcionam os grupos de sincronização e o gerenciamento de abas?
4. Quais informações exatas devem ser persistidas e restauradas nas sessões?
5. Que integração com MT5 atende aos requisitos reais de latência, confiabilidade e compatibilidade?
6. Quais requisitos de segurança, desempenho e recuperação de falhas serão necessários?
7. Como será a experiência visual e a navegação em WinUI 3?
8. Qual o limite entre a primeira entrega e as capacidades futuras?
9. Como organizar a colaboração entre diferentes agentes e eventuais implementações alternativas?
10. Quais evidências do projeto anterior precisam ser recuperadas antes de decidir a arquitetura?

## 9. Próximos passos sugeridos

1. Revisar este rascunho com o idealizador do produto.
2. Corrigir interpretações, acrescentar ideias e registrar decisões explícitas.
3. Evoluir a visão até uma primeira versão aprovada.
4. Aprofundar o Discovery com necessidades, cenários de uso, prioridades, riscos e hipóteses.
5. Produzir os demais artefatos apenas quando sua utilidade estiver clara.

---

**Nota de governança:** a versão 0.1 é um ponto de partida para discussão. Publicação e commits não significam aprovação do conteúdo nem autorização para iniciar a implementação.
