# Armazenamento-de-estoque-

#dicionario para armaenamento produtos
estoque = {}
#fazer um menu do estoque
while True:
    print('MENU DO ESTOQUE')
    print('1 Adicionar produto')
    print('2 Ver estoque')
    print('3 Atualizar o estoque')
    print('4 remover produto')
    print('5 sair')

#vai uma opçao para cada parte
    opção = input("escolha uma opção: ")

    if opção == "1":
        codigo = input("Codigo do produto: ")
        nome = input("Nome do produto: ")
        quantidade =  int(input('Quantidade: '))
        estoque[codigo] = {"nome": nome, "quantidade": quantidade}
        print(f"Produto {nome} adicionado no estoque!")

    elif opção == "2":
        if not estoque:
            print("Estoque vazio")

        else:
            print("ESTOQUE ATUAL")
            for cod, info in estoque.items():
                print(f'Codigo: {cod} | Produto: {info["nome"]} | Qauntidade: {info["quantidade"]}')

    elif opção == "3":
        codigo = input("Digite o codigo do produto para atualizar: ")
        if codigo in estoque:
            nova_qtd = int(input('Nova quantidade: '))
            estoque[codigo]["quantidade"] = nova_qtd
            print("Quantidade atualizada com sucesso!")

        else:
            print("Produto não encontrado!")

    elif opção == "4":
        codigo = input("Digite o codigo do produto para remover: ")
        if codigo in estoque:
            del estoque[codigo]
            print('Produto removido com sucesso!')

        else:
            print("produto não encontrado!")

    elif opção == "5":
        print("Saindo do sitema e estoque!")
        break

    else:
        print("Opcão invalida, Tente novamente!")

