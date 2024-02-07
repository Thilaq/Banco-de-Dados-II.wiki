Aqui serão colocadas em ordem atividades e projetos passados na matéria de BCII.

# 1.Atividade Prática.

### * Crie uma classe chamada "Círculo" que possua um atributo para armazenar o raio e métodos para calcular a área e o perímetro do círculo.
public class Circulo {
    private double raio;

    public Circulo(double raio) {
        this.raio = raio;
    }

    public double calcularArea() {
        return Math.PI * Math.pow(raio, 2);
    }

    public double calcularPerimetro() {
        return 2 * Math.PI * raio;
    }

    public static void main(String[] args) {
        Circulo circulo = new Circulo(5.0);
        System.out.println("Área do círculo: " + circulo.calcularArea());
        System.out.println("Perímetro do círculo: " + circulo.calcularPerimetro());
    }
}


### * Implemente uma classe chamada "ContaBancaria" que possua atributos para armazenar o número da conta, nome do titular e saldo. Adicione métodos para realizar depósitos e saques.
public class ContaBancaria {
    private int numeroConta;
    private String nomeTitular;
    private double saldo;

    public ContaBancaria(int numeroConta, String nomeTitular, double saldoInicial) {
        this.numeroConta = numeroConta;
        this.nomeTitular = nomeTitular;
        this.saldo = saldoInicial;
    }

    public void realizarDeposito(double valorDeposito) {
        saldo += valorDeposito;
        System.out.println("Depósito de " + valorDeposito + " realizado. Novo saldo: " + saldo);
    }

    public void realizarSaque(double valorSaque) {
        if (valorSaque <= saldo) {
            saldo -= valorSaque;
            System.out.println("Saque de " + valorSaque + " realizado. Novo saldo: " + saldo);
        } else {
            System.out.println("Saldo insuficiente para realizar o saque.");
        }
    }

    public static void main(String[] args) {
        ContaBancaria conta = new ContaBancaria(12345, "João Silva", 1000.0);
        conta.realizarDeposito(500.0);
        conta.realizarSaque(200.0);
    }
}


### * Crie uma classe chamada "Retângulo" que possua atributos para armazenar a largura e a altura. Implemente métodos para calcular a área e o perímetro do retângulo.
public class Retangulo {
    private double largura;
    private double altura;

    public Retangulo(double largura, double altura) {
        this.largura = largura;
        this.altura = altura;
    }

    public double calcularArea() {
        return largura * altura;
    }

    public double calcularPerimetro() {
        return 2 * (largura + altura);
    }

    public static void main(String[] args) {
        Retangulo retangulo = new Retangulo(5.0, 3.0);
        System.out.println("Área do retângulo: " + retangulo.calcularArea());
        System.out.println("Perímetro do retângulo: " + retangulo.calcularPerimetro());
    }
}

### * Implemente uma classe chamada "Aluno" que possua atributos para armazenar o nome, a matrícula e as notas de um aluno. Adicione métodos para calcular a média das notas e verificar a situação do aluno (aprovado ou reprovado).
public class Aluno {
    private String nome;
    private int matricula;
    private double[] notas;

    public Aluno(String nome, int matricula, double[] notas) {
        this.nome = nome;
        this.matricula = matricula;
        this.notas = notas;
    }

    public double calcularMedia() {
        double soma = 0;
        for (double nota : notas) {
            soma += nota;
        }
        return soma / notas.length;
    }

    public String verificarSituacao() {
        double media = calcularMedia();
        if (media >= 7.0) {
            return "Aprovado";
        } else {
            return "Reprovado";
        }
    }

    public static void main(String[] args) {
        double[] notasAluno = {8.5, 7.0, 6.5};
        Aluno aluno = new Aluno("Maria", 12345, notasAluno);
        System.out.println("Média do aluno: " + aluno.calcularMedia());
        System.out.println("Situação do aluno: " + aluno.verificarSituacao());
    }
}


### * Crie uma classe chamada "Funcionário" com atributos para armazenar o nome, o salário e o cargo do funcionário. Implemente métodos para calcular o salário líquido, considerando descontos de impostos e benefícios.
public class Funcionario {
    private String nome;
    private double salario;
    private String cargo;

    public Funcionario(String nome, double salario, String cargo) {
        this.nome = nome;
        this.salario = salario;
        this.cargo = cargo;
    }

    public double calcularSalarioLiquido() {
        // Implemente o cálculo do salário líquido considerando descontos e benefícios
        // Exemplo simples: desconto de 10% para impostos
        double descontoImpostos = salario * 0.1;
        double salarioLiquido = salario - descontoImpostos;
        return salarioLiquido;
    }

    public static void main(String[] args) {
        Funcionario funcionario = new Funcionario("João", 3000.0, "Analista");
        System.out.println("Salário líquido: " + funcionario.calcularSalarioLiquido());
    }
}


### * Implemente uma classe chamada "Produto" que possua atributos para armazenar o nome, o preço e a quantidade em estoque. Adicione métodos para calcular o valor total em estoque e verificar se o produto está disponível.
public class Produto {
    private String nome;
    private double preco;
    private int quantidadeEstoque;

    public Produto(String nome, double preco, int quantidadeEstoque) {
        this.nome = nome;
        this.preco = preco;
        this.quantidadeEstoque = quantidadeEstoque;
    }

    public double calcularValorTotalEmEstoque() {
        return preco * quantidadeEstoque;
    }

    public boolean verificarDisponibilidade() {
        return quantidadeEstoque > 0;
    }

    public static void main(String[] args) {
        Produto produto = new Produto("Notebook", 2500.0, 5);
        System.out.println("Valor total em estoque: " + produto.calcularValorTotalEmEstoque());
        System.out.println("Disponibilidade do produto: " + (produto.verificarDisponibilidade() ? "Disponível" : "Indisponível"));
    }
}


### * Crie uma classe chamada "Triângulo" com atributos para armazenar os três lados do triângulo. Implemente métodos para verificar se é um triângulo válido e calcular sua área.
public class Triangulo {
    private double lado1;
    private double lado2;
    private double lado3;

    public Triangulo(double lado1, double lado2, double lado3) {
        this.lado1 = lado1;
        this.lado2 = lado2;
        this.lado3 = lado3;
    }

    public boolean verificarTrianguloValido() {
        // Implemente a lógica para verificar se é um triângulo válido
        return (lado1 + lado2 > lado3) && (lado1 + lado3 > lado2) && (lado2 + lado3 > lado1);
    }

    public double calcularArea() {
        // Implemente o cálculo da área do triângulo
        // (Fórmula de Heron)
        double semiperimetro = (lado1 + lado2 + lado3) / 2;
        double area = Math.sqrt(semiperimetro * (semiperimetro - lado1) * (semiperimetro - lado2) * (semiperimetro - lado3));
        return area;
    }

    public static void main(String[] args) {
        Triangulo triangulo = new Triangulo(3.0, 4.0, 5.0);
        if (triangulo.verificarTrianguloValido()) {
            System.out.println("Área do triângulo: " + triangulo.calcularArea());
        } else {
            System.out.println("Os lados informados não formam um triângulo válido.");
        }
    }
}


### * Implemente uma classe chamada "Carro" com atributos para armazenar a marca, o modelo e a velocidade atual do carro. Adicione métodos para acelerar, frear e exibir a velocidade atual.
public class Carro {
    private String marca;
    private String modelo;
    private double velocidadeAtual;

    public Carro(String marca, String modelo) {
        this.marca = marca;
        this.modelo = modelo;
        this.velocidadeAtual = 0.0;
    }

    public void acelerar(double aumentoVelocidade) {
        velocidadeAtual += aumentoVelocidade;
    }

    public void frear(double reducaoVelocidade) {
        if (velocidadeAtual - reducaoVelocidade >= 0) {
            velocidadeAtual -= reducaoVelocidade;
        } else {
            velocidadeAtual = 0;
        }
    }

    public void exibirVelocidadeAtual() {
        System.out.println("Velocidade atual: " + velocidadeAtual + " km/h");
    }

    public static void main(String[] args) {
        Carro carro = new Carro("Toyota", "Corolla");
        carro.acelerar(50);
        carro.exibirVelocidadeAtual();
        carro.frear(20);
        carro.exibirVelocidadeAtual();
    }
}


### * Crie uma classe chamada "Paciente" que possua atributos para armazenar o nome, a idade e o histórico de consultas de um paciente. Implemente métodos para adicionar uma nova consulta ao histórico e exibir as consultas realizadas.
import java.util.ArrayList;
import java.util.List;

public class Paciente {
    private String nome;
    private int idade;
    private List<String> historicoConsultas;

    public Paciente(String nome, int idade) {
        this.nome = nome;
        this.idade = idade;
        this.historicoConsultas = new ArrayList<>();
    }

    public void adicionarConsulta(String consulta) {
        historicoConsultas.add(consulta);
    }

    public void exibirHistoricoConsultas() {
        System.out.println("Histórico de consultas:");
        for (String consulta : historicoConsultas) {
            System.out.println("- " + consulta);
        }
    }

    public static void main(String[] args) {
        Paciente paciente = new Paciente("Maria", 30);
        paciente.adicionarConsulta("Consulta de rotina");
        paciente.adicionarConsulta("Exame de sangue");
        paciente.exibirHistoricoConsultas();
    }
}


### * Implemente uma classe chamada "Livro" com atributos para armazenar o título, o autor e o número de páginas do livro. Adicione métodos para emprestar o livro, devolvê-lo e verificar se está disponível.
public class Livro {
    private String titulo;
    private String autor;
    private int numPaginas;
    private boolean disponivel;

    public Livro(String titulo, String autor, int numPaginas) {
        this.titulo = titulo;
        this.autor = autor;
        this.numPaginas = numPaginas;
        this.disponivel = true;
    }

    public void emprestarLivro() {
        if (disponivel) {
            disponivel = false;
            System.out.println("Livro emprestado com sucesso.");
        } else {
            System.out.println("Livro não disponível para empréstimo.");
        }
    }

    public void devolverLivro() {
        if (!disponivel) {
            disponivel = true;
            System.out.println("Livro devolvido com sucesso.");
        } else {
            System.out.println("Livro já está disponível.");
        }
    }

    public boolean verificarDisponibilidade() {
        return disponivel;
    }

    public static void main(String[] args) {
        Livro livro = new Livro("O Senhor dos Anéis", "J.R.R. Tolkien", 1000);
        livro.emprestarLivro();
        livro.devolverLivro();
    }
}




