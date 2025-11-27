 Desafio Free Fire –

Este repositório contém as quatro fases do desafio **Free Fire**.

Todas as fases foram implementadas em C, utilizando:  
- `structs`  
- vetores  
- modularização por funções  
- busca sequencial e binária  
- ordenação  
- gravação e leitura de arquivos  
- sistema de jogador completo (Fase Mestre)


 Fase 1 – Novato  
### *Introdução a Struct e Vetores*

**Conteúdo implementado:**
- Criação da `struct Item`
- Vetor com até 10 itens
- Inserção de itens
- Remoção de itens
- Listagem dos itens cadastrados
- Busca sequencial
- Menu básico com operações do inventário

Fase 2 – Aventureiro  
### *Ordenação e Busca Binária*

**Conteúdo implementado:**
- Vetor ampliado para 20 itens
- Função de ordenação (Bubble Sort ou Selection Sort)
- Busca binária por nome
- Listagem ordenada
- Menu atualizado para busca avançada


#  Fase 3 – Sobrevivente  
### *Persistência de Dados com Arquivos*

**Conteúdo implementado:**
- Salvamento do inventário em arquivo (`inventario.txt`)
- Leitura do inventário a partir do arquivo
- Manutenção da ordenação após carregar
- Menu com opções de salvar e carregar

 
### *Sistema Completo de Jogador*

**Conteúdo implementado:**
- Criação da `struct Jogador` contendo:
  - nickname
  - vida
  - nível
  - inventário
- Sistema de status completo
- Uso de itens de cura
- Inserção, remoção e busca dentro do inventário do jogador
- Salvamento e carregamento completo do jogador (`player.txt`)
- Menu com submenus organizados
