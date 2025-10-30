# Codigo-# Dicionário que armazena o total de itens doados
inventario = {
    "alimentos": 0,
    "roupas": 0
}

# Lista que guarda o histórico de doadores e suas doações
doadores = []

# Função para adicionar uma nova doação
def adicionar_doacao():
    nome = input("Nome do doador: ")
    tipo = input("Tipo da doação (alimentos/roupas): ").lower()
    quantidade = int(input("Quantidade doada: "))
    descricao = input("Descrição da doação (ex: arroz 5kg, short tamanho M): ")

    # Verifica se o tipo de doação é válido
    if tipo in inventario:
        inventario[tipo] += quantidade
        # Adiciona o doador à lista com a descrição
        doadores.append({
            "nome": nome,
            "tipo": tipo,
            "quantidade": quantidade,
            "descricao": descricao
        })
        print(f"Doação registrada com sucesso!\n")
    else:
        print("Tipo de doação inválido. Use 'alimentos' ou 'roupas'.\n")

# Função para mostrar o resumo total das doações
def mostrar_resumo():
    print("\nResumo das Doações:")
    print(f"Total de alimentos doados: {inventario['alimentos']}")
    print(f"Total de roupas doadas: {inventario['roupas']}\n")

# Função para listar todos os doadores e suas doações
def listar_doadores():
    print("\nLista de Doadores:")
    for d in doadores:
        print(f"{d['nome']} doou {d['quantidade']} {d['tipo']} - {d['descricao']}")
    print()

# Menu principal do programa
def menu():
    while True:
        print("1. Adicionar doação")
        print("2. Mostrar resumo")
        print("3. Listar doadores")
        print("4. Sair")
        opcao = input("Escolha uma opção: ")

        # Chama a função correspondente à opção escolhida
        if opcao == "1":
            adicionar_doacao()
        elif opcao == "2":
            mostrar_resumo()
        elif opcao == "3":
            listar_doadores()
        elif opcao == "4":
            print("Encerrando o sistema.")
            break
        else:
            print("Opção inválida. Tente novamente.\n")

# Inicia o programa chamando o menu
menu()


