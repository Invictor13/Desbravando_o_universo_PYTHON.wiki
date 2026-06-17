# 🛠️ Desafio Final: Gerenciador de Tarefas Acadêmicas

![Status](https://img.shields.io/badge/Desafio-Pr%C3%A1tico-orange?style=flat-square)
![Dificuldade](https://img.shields.io/badge/Dificuldade-Iniciante-green?style=flat-square)

Parabéns por chegar até o fim da nossa trilha de Sintaxe Básica! Chegou a hora de consolidar tudo o que você aprendeu nas páginas anteriores (Variáveis, Condicionais, Loops, Listas e Dicionários) construindo um script real.

---

## 📋 O Problema

Você deve construir um programa em Python simulando um terminal interativo para gerenciar uma lista de tarefas ou atividades acadêmicas.

### Requisitos do Sistema:
1. **Menu Interativo (`while`):** O programa deve rodar continuamente exibindo um menu de opções até que o usuário digite a opção para sair.
2. **Cadastro de Atividades (`dict` + `list`):** Cada atividade deve ser um dicionário contendo o `nome` da atividade e o `prazo` (ex: "Amanhã", "Próxima semana"). Essas atividades devem ser armazenadas dentro de uma lista principal.
3. **Estrutura de Decisão (`if/elif/else`):** * Se o usuário escolher adicionar, o programa pede o nome e o prazo e insere na lista.
   * Se escolher visualizar, o programa percorre a lista (`for`) e exibe todas as tarefas formatadas.
   * Se escolher sair, o programa quebra o loop (`break`).

---

## 💻 Código Base de Partida

Você pode copiar o esqueleto abaixo e implementar as regras de negócio nos locais indicados por comentários:

```python
# Lista principal para armazenar os dicionários de tarefas
tarefas = []

while True:
    print("\n=== GERENCIADOR DE TAREFAS ===")
    print("1. Adicionar Tarefa")
    print("2. Listar Tarefas")
    print("3. Sair")
    
    opcao = input("Escolha uma opção: ")
    
    if opcao == "1":
        nome = input("Nome da tarefa/atividade: ")
        prazo = input("Prazo de entrega: ")
        
        # 💡 SEU CÓDIGO AQUI: Crie o dicionário e adicione (.append) na lista tarefas
        
    elif opcao == "2":
        if len(tarefas) == 0:
            print("\nNenhuma tarefa cadastrada ainda!")
        else:
            print("\n--- SUAS TAREFAS ---")
            # 💡 SEU CÓDIGO AQUI: Faça um loop 'for' para exibir cada tarefa cadastrada
            
    elif opcao == "3":
        print("Encerrando o gerenciador... Bons estudos!")
        break
    else:
        print("Opção inválida! Tente novamente.")
```

---

## 🤝 Como Enviar sua Resolução (Open-Source)

Não guarde o código só para você! Como nosso repositório é focado em comunidade, siga os passos abaixo para registrar sua resposta:

1. Crie uma subpasta com o seu **nome de usuário do GitHub** dentro do diretório `03_Comunidade/` do repositório principal.
2. Salve seu script dentro dela com o nome `desafio_sintaxe.py`.
3. Faça o envio via Pull Request para que seu gabarito fique registrado na nossa galeria de desenvolvedores!

---
[⬅️ Voltar para a Aula 6: Listas & Dicionários](6.-Listas-&-Dicionarios) | [🏠 Ir para a Página Inicial](Home)