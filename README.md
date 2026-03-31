# AtivBonus
```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.Scanner;

class Numero {
    private ArrayList<Integer> lista;

    public Numero() {
        lista = new ArrayList<>();
    }

    public void adicionarNumero(int num) {
        lista.add(num);
        System.out.println("Número adicionado com sucesso!");
    }

    public void listarNumeros() {
        if (lista.isEmpty()) {
            System.out.println("Lista vazia.");
        } else {
            System.out.println("Números na lista:");
            for (int i = 0; i < lista.size(); i++) {
                System.out.println("Índice " + i + ": " + lista.get(i));
            }
        }
    }

    public void listarPares() {
        System.out.println("Números pares:");
        for (int num : lista) {
            if (num % 2 == 0) {
                System.out.println(num);
            }
        }
    }

    public void listarImpares() {
        System.out.println("Números ímpares:");
        for (int num : lista) {
            if (num % 2 != 0) {
                System.out.println(num);
            }
        }
    }

    public void atualizarNumero(int indice, int novoNumero) {
        if (indice >= 0 && indice < lista.size()) {
            lista.set(indice, novoNumero);
            System.out.println("Número atualizado!");
        } else {
            System.out.println("Índice inválido.");
        }
    }

    public void removerNumero(int indice) {
        if (indice >= 0 && indice < lista.size()) {
            lista.remove(indice);
            System.out.println("Número removido!");
        } else {
            System.out.println("Índice inválido.");
        }
    }

    public void buscarNumero(int num) {
        if (lista.contains(num)) {
            System.out.println("Número encontrado na lista.");
        } else {
            System.out.println("Número não encontrado.");
        }
    }

    public void exibirMedia() {
        if (lista.isEmpty()) {
            System.out.println("Lista vazia.");
            return;
        }

        double soma = 0;
        for (int num : lista) {
            soma += num;
        }

        double media = soma / lista.size();
        System.out.println("Média: " + media);
    }

    public void exibirMaxMin() {
        if (lista.isEmpty()) {
            System.out.println("Lista vazia.");
            return;
        }

        int max = Collections.max(lista);
        int min = Collections.min(lista);

        System.out.println("Maior número: " + max);
        System.out.println("Menor número: " + min);
    }

    public void ordenarCrescente() {
        Collections.sort(lista);
        System.out.println("Lista ordenada em ordem crescente.");
    }

    public void ordenarDecrescente() {
        Collections.sort(lista, Collections.reverseOrder());
        System.out.println("Lista ordenada em ordem decrescente.");
    }
}

public class TestaNumero {
    public static void main(String[] args) {
        Scanner sc = new Scanner(System.in);
        Numero numero = new Numero();
        int opcao;

        do {
            System.out.println("\n MENU ");
            System.out.println("1 - Adicionar Número");
            System.out.println("2 - Listar Números");
            System.out.println("3 - Listar Pares");
            System.out.println("4 - Listar Ímpares");
            System.out.println("5 - Atualizar Número");
            System.out.println("6 - Deletar Número");
            System.out.println("7 - Buscar Número");
            System.out.println("8 - Exibir Média");
            System.out.println("9 - Exibir Máximo e Mínimo");
            System.out.println("10 - Ordenar Crescente");
            System.out.println("11 - Ordenar Decrescente");
            System.out.println("0 - Sair");

            System.out.print("Escolha uma opção: ");
            opcao = sc.nextInt();

            switch (opcao) {
                case 1:
                    System.out.print("Digite o número: ");
                    int num = sc.nextInt();
                    numero.adicionarNumero(num);
                    break;

                case 2:
                    numero.listarNumeros();
                    break;

                case 3:
                    numero.listarPares();
                    break;

                case 4:
                    numero.listarImpares();
                    break;

                case 5:
                    System.out.print("Digite o índice: ");
                    int indiceAtualizar = sc.nextInt();
                    System.out.print("Digite o novo número: ");
                    int novoNum = sc.nextInt();
                    numero.atualizarNumero(indiceAtualizar, novoNum);
                    break;

                case 6:
                    System.out.print("Digite o índice para remover: ");
                    int indiceRemover = sc.nextInt();
                    numero.removerNumero(indiceRemover);
                    break;

                case 7:
                    System.out.print("Digite o número para buscar: ");
                    int buscar = sc.nextInt();
                    numero.buscarNumero(buscar);
                    break;

                case 8:
                    numero.exibirMedia();
                    break;

                case 9:
                    numero.exibirMaxMin();
                    break;

                case 10:
                    numero.ordenarCrescente();
                    break;

                case 11:
                    numero.ordenarDecrescente();
                    break;

                case 0:
                    System.out.println("Encerrando...");
                    break;

                default:
                    System.out.println("Opção inválida.");
            }

        } while (opcao != 0);

        sc.close();
    }
}
```
