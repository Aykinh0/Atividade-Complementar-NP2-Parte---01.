# Atividade-Complementar-NP2-Parte---01.

print("=" * 80)
print("--- BEM-VINDO AO SISTEMA DE CONTROLE DE NOTAS ---".center(80) )
print("=" * 80)

def contagem_aluno():
    while True:
        try:
            alunos = []
            nome_professor = input("INSIRA O NOME DO PROFESSOR: ")
            nome_disciplina = input("INSIRA O NOME DO DISCIPLINA: ")
            numero_aluno_matriculado = int(input("INSIRA A QUANTIDADE DE ALUNOS A SER MATRICULADO: "))

            for i in range(numero_aluno_matriculado):
                print(f"\nCADASTRO DO {i + 1}º ALUNO")

                nome_aluno = input("NOME DO ALUNO: ")
                nota_p1 = float(input("NOTA DA P1: "))
                nota_p2 = float(input("NOTA DA P2: "))
                # calcular média
                media = (nota_p1 + nota_p2) / 2
                if media >= 6:
                    situacao = "APROVADO"
                else:
                    situacao = "REPROVADO"

                # Armazenar na matriz (lista de listas)
                dados_aluno = [nome_aluno, nota_p1, nota_p2, media, situacao]
                alunos.append(dados_aluno)
            while True:
                print("=" * 80)
                print(f"---ESCOLHA UMA DAS OPÇÕES ABAIXO:---".center(80))
                print("=" * 80)
                print("1.GERAR RELATÓRIO COMPLETO".center(80))
                print("2.INICIAR CADASTRO   ".center(80))
                print("3.SAIR DO SISTEMA         ".center(80))
                print("-" * 80)
                try:
                    opcao_professor = int(input("INSIRA O NÚMERO DA SUA OPÇÃO: "))
                    if opcao_professor == 1:
                        print("---RELATÓRIO GERADO---".center(80))
                        print("=" * 80)
                        print(f"PROFESSOR: {nome_professor}")
                        print(f"DISCIPLINA: {nome_disciplina}")
                        print(f"ALUNOS MATRICULADOS: {numero_aluno_matriculado}")
                        print("-" * 80)

                        for aluno in alunos:
                            nome = aluno[0]
                            p1 = aluno[1]
                            p2 = aluno[2]
                            medias = aluno[3]
                            resultado = aluno[4]
                            print(f"{nome:10} NP1: {p1:.1f} NP2: {p2:.1f} Média: {medias:.1f} Situação: {resultado}")
                        print("-" * 80)
                        continue
                    elif opcao_professor == 2:
                        return contagem_aluno()
                    elif opcao_professor == 3:
                        print("=" * 80)
                        print("---SISTEMA ENCERRADO--".center(80))
                        print("=" * 80)
                        return    """encerra o programa"""
                    else:
                        print("=" * 80)
                        print("---ENTRADA NEGADA---".center(80))
                        print("=" * 80)

                except ValueError:
                 print("---INSIRA UM NÚMERO VÁLIDO---")
        except ValueError:
          print("---INSIRA OS DADOS CORRETOS---")

if __name__ == "__main__":
    contagem_aluno()
