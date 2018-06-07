//package br.ufg.inf.es.integracao;

import com.mongodb.*;
import com.mongodb.client.MongoCollection;
import com.mongodb.client.MongoCursor;
import com.mongodb.client.MongoDatabase;

import org.bson.Document;
import java.net.UnknownHostException;
import java.util.Arrays;
import java.util.List;
import java.util.Scanner;

/**
 * Created by aluno on 04/06/18.
 *
 * Casos de Uso:
 * Criar identificação. Uma nova identificação é produzida para um indivíduo a
 * ser assistido pela instituição. Observe que é possível que o indivíduo já
 * esteja devidamente identificado pela instituição em questão e, neste caso,
 * trata-se do acréscimo de uma identificação para tal indivíduo.
 *
 * Atualizar identificação. Elementos de uma identificação existente são
 * alterados para refletir, por exemplo, o novo endereço de um paciente ou
 * o acréscimo de um contato.
 *
 * Localizar identificação. A busca por uma identificação ocorre, por exemplo,
 * quando um paciente procura por assistência. Em geral, nome, nome da mãe,
 * data de nascimento e sexo são alguns dos elementos empregados para a busca
 * e suficientes para localizar um único indivíduo. A busca, portanto, deve
 * contemplar vários outros campos.
 *
 * Consultar identificação. Dado um indivíduo, o usuário deve consultar as
 * informações correspondentes.
 */

public class Main {
    public static void main(String[] args) {
        Scanner ler = new Scanner(System.in);

        banco();

        int opcao = 1;

        while (opcao != 0) {

            System.out.println("Selecione 1 para consultar os dados de um usuário.\n" +
                    "Selecione 2 para registrar um novo usuário.\n" +
                    "Selecione 3 para atualizar os dados de um usuário.\n" +
                    "Selecione 0 para sair.\n");
            opcao = ler.nextInt();


            switch (opcao) {
                case 1:
                    consultarCadastro();
                    break;

                case 2:
                    criarCadastro();
                    break;

                case 3:
                    atualizarCadastro();
                    break;

                case 0:
                    break;

                default:
                    System.out.println("Valor inválido");
            }

        }

    }

    public static void consultarCadastro() {

    }

    public static void criarCadastro() {
        //Certidão
        String tipo_certidao = "";
        String cartorio = "";
        String livro = "";
        String folha = "";
        String termo = "";

        //Comunicação
        String meio = "";
        String preferencia = "";
        String detalhe = "";
        String uso_comunicacao = "";

        //CTPS
        String serie = "";
        String estado_ctps = "";

        //Dado Demográfico
        //    String data_obito = ""; //////////////////////////
        //    String data_nascimento = "";////////////////////
        //    String nacionalidade = "";///////////////
        String sexo = "";
        String nome_da_mae = "";
        String nome_do_pai = "";
        String situacao_familiar = "";
        String raca_cor = "";
        String comentario = "";
        String fonte_notificacao_obito = "";
        String nascimento_pluralidade = "";
        String nascimento_ordem = "";
        String nascimento_seguimento = "";

        //Data
        String data = "";
        String acuracia = "";

        //Endereço
        String key_endereco = "";
        //    String data_inicio_endereco = ""; /////
        //    String data_fim_endereco = "";//////
        //    String linha_endereco = "";///////
        String bairro = "";
        String distrito = "";
        String codigo_municipio = "";
        String estado_endereco = "";
        String CEP = "";
        String caixa_postal = "";
        String pais_endereco = "";
        String tipo_endereco = "";

        //Identificador
        String key_identificador = "";
        //    String CTPS = ""; /////
        //    String certidao = "";/////
        //    String titulo_eleitoral = "";//////
        //    String vinculo_identificador = "";/////
        String designacao = "";
        String area = "";
        String emissor = "";
        String data_identificador = "";
        String tipo_identificador = "";

        //Indivíduo
        String key_individuo = "";
        //    String[] endereco;//////////
        //    String dado_demografico = "";//////////
        //    String[] comunicacao;///////////
        //    String[] nome;////////////////
        //    String[] identificador;////////////
        //    String[] vinculo;///////////////////

        //Linha de Endereço
        String ordem = "";
        String linha = "";

        //Nacionalidade
        String municipio = "";
        String estado = "";
        String pais = "";
        String data_entrada_pais = "";

        //Nome
        String key_nome = "";
        //    String utilizacao_nome = "";/////////////
        //    String representacao = "";/////////////////
        String titulos = "";
        String nomes = "";
        String sobrenomes = "";
        String sufixos = "";
        String preferido = "";
        String uso_condicional = "";

        //Representação
        String utilizacao = "";
        String alternativa = "";

        //Titulo de Eleitor
        String secao = "";
        String zona = "";

        //Utilização
        String uso = "";
        String data_icial_utilizacao = "";
        String data_final_utilizacao = "";

        //Vinculo
        String relacionamento = "";
        String data_inicio_vinculo = "";
        String data_fim_vinculo = "";

        Scanner informacao = new Scanner(System.in);

        //Certidão
        System.out.println("Digite o ... \n");
        tipo_certidao = informacao.nextLine();
        System.out.println("Digite o ... \n");
        cartorio = informacao.nextLine();
        System.out.println("Digite o ... \n");
        livro = informacao.nextLine();
        System.out.println("Digite o ... \n");
        folha = informacao.nextLine();
        System.out.println("Digite o ... \n");
        termo = informacao.nextLine();


//Comunicação
        System.out.println("Digite o ... \n");
        meio = informacao.nextLine();
        System.out.println("Digite o ... \n");
        preferencia = informacao.nextLine();
        System.out.println("Digite o ... \n");
        detalhe = informacao.nextLine();
        System.out.println("Digite o ... \n");
        uso_comunicacao = informacao.nextLine();


//CTPS
        System.out.println("Digite o ... \n");
        serie = informacao.nextLine();
        System.out.println("Digite o ... \n");
        estado_ctps = informacao.nextLine();


//Dado Demográfico
//    String data_obito = ""; //////////////////////////
//    String data_nascimento = "";////////////////////
//    String nacionalidade = "";///////////////
        System.out.println("Digite o ... \n");
        sexo = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nome_da_mae = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nome_do_pai = informacao.nextLine();
        System.out.println("Digite o ... \n");
        situacao_familiar = informacao.nextLine();
        System.out.println("Digite o ... \n");
        raca_cor = informacao.nextLine();
        System.out.println("Digite o ... \n");
        comentario = informacao.nextLine();
        System.out.println("Digite o ... \n");
        fonte_notificacao_obito = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nascimento_pluralidade = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nascimento_ordem = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nascimento_seguimento = informacao.nextLine();


//Data
        System.out.println("Digite o ... \n");
        data = informacao.nextLine();
        System.out.println("Digite o ... \n");
        acuracia = informacao.nextLine();


//Endereço
        System.out.println("Digite o ... \n");
        key_endereco = informacao.nextLine();

//    String data_inicio_endereco = ""; /////
//    String data_fim_endereco = "";//////
//    String linha_endereco = "";///////
        System.out.println("Digite o ... \n");
        bairro = informacao.nextLine();
        System.out.println("Digite o ... \n");
        distrito = informacao.nextLine();
        System.out.println("Digite o ... \n");
        codigo_municipio = informacao.nextLine();
        System.out.println("Digite o ... \n");
        estado_endereco = informacao.nextLine();
        System.out.println("Digite o ... \n");
        CEP = informacao.nextLine();
        System.out.println("Digite o ... \n");
        caixa_postal = informacao.nextLine();
        System.out.println("Digite o ... \n");
        pais_endereco = informacao.nextLine();
        System.out.println("Digite o ... \n");
        tipo_endereco = informacao.nextLine();


//Identificador
        System.out.println("Digite o ... \n");
        key_identificador = informacao.nextLine();

//    String CTPS = ""; /////
//    String certidao = "";/////
//    String titulo_eleitoral = "";//////
//    String vinculo_identificador = "";/////
        System.out.println("Digite o ... \n");
        designacao = informacao.nextLine();
        System.out.println("Digite o ... \n");
        area = informacao.nextLine();
        System.out.println("Digite o ... \n");
        emissor = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_identificador = informacao.nextLine();
        System.out.println("Digite o ... \n");
        tipo_identificador = informacao.nextLine();


//Indivíduo
        System.out.println("Digite o ... \n");
        key_individuo = informacao.nextLine();

//    String[] endereco;//////////
//    String dado_demografico = "";//////////
//    String[] comunicacao;///////////
//    String[] nome;////////////////
//    String[] identificador;////////////
//    String[] vinculo;///////////////////

//Linha de Endereço
        System.out.println("Digite o ... \n");
        ordem = informacao.nextLine();
        System.out.println("Digite o ... \n");
        linha = informacao.nextLine();


//Nacionalidade
        System.out.println("Digite o ... \n");
        municipio = informacao.nextLine();
        System.out.println("Digite o ... \n");
        estado = informacao.nextLine();
        System.out.println("Digite o ... \n");
        pais = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_entrada_pais = informacao.nextLine();


//Nome
        System.out.println("Digite o ... \n");
        key_nome = informacao.nextLine();

//    String utilizacao_nome = "";/////////////
//    String representacao = "";/////////////////
        System.out.println("Digite o ... \n");
        titulos = informacao.nextLine();
        System.out.println("Digite o ... \n");
        nomes = informacao.nextLine();
        System.out.println("Digite o ... \n");
        sobrenomes = informacao.nextLine();
        System.out.println("Digite o ... \n");
        sufixos = informacao.nextLine();
        System.out.println("Digite o ... \n");
        preferido = informacao.nextLine();
        System.out.println("Digite o ... \n");
        uso_condicional = informacao.nextLine();


//Representação
        System.out.println("Digite o ... \n");
        utilizacao = informacao.nextLine();
        System.out.println("Digite o ... \n");
        alternativa = informacao.nextLine();


//Titulo de Eleitor
        System.out.println("Digite o ... \n");
        secao = informacao.nextLine();
        System.out.println("Digite o ... \n");
        zona = informacao.nextLine();


//Utilização
        System.out.println("Digite o ... \n");
        uso = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_icial_utilizacao = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_final_utilizacao = informacao.nextLine();


//Vinculo
        System.out.println("Digite o ... \n");
        relacionamento = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_inicio_vinculo = informacao.nextLine();
        System.out.println("Digite o ... \n");
        data_fim_vinculo = informacao.nextLine();


    }

    public static void atualizarCadastro() {

    }

    public static void banco() {

        /********************************************************/
        MongoClient mongoClient = null;

        MongoClientURI uri = new MongoClientURI("mongodb://beatriz:123qwe@ds247690.mlab.com:47690/cadastro");
        MongoClient cli = new MongoClient(uri);
        MongoDatabase db = cli.getDatabase(uri.getDatabase());

        MongoCollection<Document> user =  db.getCollection("user");
        MongoCursor<Document> cursor = user.find().iterator();

//        Document novoUser = new Document("name","iiiii");
//        user.insertOne(novoUser);

//        Document updDocument = new Document("name", "Alii");
//        individuos.updateOne(updDocument, new Document("$set", new Document("idade", 2)));

        try {
            while (cursor.hasNext()){
                Document doc = cursor.next();
                System.out.println(doc.get("name"));
                System.out.println(doc.get("nascionalidade"));
            }
        } catch (Exception e){
            System.out.println(e);
        }
    }

    public static void cadastrar() {
        //Certidão
        String tipo_certidao = "";
        String cartorio = "";
        String livro = "";
        String folha = "";
        String termo = "";

        //Comunicação
        String meio = "";
        String preferencia = "";
        String detalhe = "";
        String uso_comunicacao = "";

        //CTPS
        String serie = "";
        String estado_ctps = "";

        //Dado Demográfico
        //    String data_obito = ""; //////////////////////////
        //    String data_nascimento = "";////////////////////
        //    String nacionalidade = "";///////////////
        String sexo = "";
        String nome_da_mae = "";
        String nome_do_pai = "";
        String situacao_familiar = "";
        String raca_cor = "";
        String comentario = "";
        String fonte_notificacao_obito = "";
        String nascimento_pluralidade = "";
        String nascimento_ordem = "";
        String nascimento_seguimento = "";

        //Data
        String data = "";
        String acuracia = "";

        //Endereço
        String key_endereco = "";
        //    String data_inicio_endereco = ""; /////
        //    String data_fim_endereco = "";//////
        //    String linha_endereco = "";///////
        String bairro = "";
        String distrito = "";
        String codigo_municipio = "";
        String estado_endereco = "";
        String CEP = "";
        String caixa_postal = "";
        String pais_endereco = "";
        String tipo_endereco = "";

        //Identificador
        String key_identificador = "";
        //    String CTPS = ""; /////
        //    String certidao = "";/////
        //    String titulo_eleitoral = "";//////
        //    String vinculo_identificador = "";/////
        String designacao = "";
        String area = "";
        String emissor = "";
        String data_identificador = "";
        String tipo_identificador = "";

        //Indivíduo
        String key_individuo = "";
        //    String[] endereco;//////////
        //    String dado_demografico = "";//////////
        //    String[] comunicacao;///////////
        //    String[] nome;////////////////
        //    String[] identificador;////////////
        //    String[] vinculo;///////////////////

        //Linha de Endereço
        String ordem = "";
        String linha = "";

        //Nacionalidade
        String municipio = "";
        String estado = "";
        String pais = "";
        String data_entrada_pais = "";

        //Nome
        String key_nome = "";
        //    String utilizacao_nome = "";/////////////
        //    String representacao = "";/////////////////
        String titulos = "";
        String nomes = "";
        String sobrenomes = "";
        String sufixos = "";
        String preferido = "";
        String uso_condicional = "";

        //Representação
        String utilizacao = "";
        String alternativa = "";

        //Titulo de Eleitor
        String secao = "";
        String zona = "";

        //Utilização
        String uso = "";
        String data_icial_utilizacao = "";
        String data_final_utilizacao = "";

        //Vinculo
        String relacionamento = "";
        String data_inicio_vinculo = "";
        String data_fim_vinculo = "";


    }

}