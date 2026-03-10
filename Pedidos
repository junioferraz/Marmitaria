def exibir_menu():
    print("-" * 60)
    print("      Bem-vindo à Loja de Marmitas do Jason Ferraz      ")
    print("-" * 60)
    print("                          Cardápio                         ")
    print("-" * 60)
    print("| Tamanho | Bife Acebolado(BA) | Filé de Frango(FF) |")
    print("|---------|--------------------|--------------------|")
    print("|    P    |      R$ 16.00      |      R$ 15.00      |")
    print("|    M    |      R$ 18.00      |      R$ 17.00      |")
    print("|    G    |      R$ 22.00      |      R$ 21.00      |")
    print("-" * 60)


def calcular_valor(sabor, tamanho):
    # Dicionário de preços: [sabor][tamanho]
    precos = {
        'BA': {'P': 16, 'M': 18, 'G': 22},
        'FF': {'P': 15, 'M': 17, 'G': 21}
    }
    return precos.get(sabor, {}).get(tamanho, 0)


def main():
    exibir_menu()
    total = 0

    while True:
        sabor = input("\nEntre com o sabor desejado (BA/FF): ").upper()
        if sabor not in ['BA', 'FF']:
            print("Sabor inválido. Tente novamente.")
            continue

        tamanho = input("Entre com o tamanho desejado (P/M/G): ").upper()
        if tamanho not in ['P', 'M', 'G']:
            print("Tamanho inválido. Tente novamente.")
            continue

        valor = calcular_valor(sabor, tamanho)
        total += valor

        print(f"Pedido adicionado: {sabor} - {tamanho} (R$ {valor:.2f})")

        if input("\nDeseja mais alguma coisa? (S/N): ").upper() != 'S':
            break

    print(f"\nO valor total a ser pago é: R$ {total:.2f}")


if __name__ == "__main__":
    main()
