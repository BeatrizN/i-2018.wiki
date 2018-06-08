
String tipo = "";
String cartorio = "";
String livro = "";
String folha = "";
String termo = "";



String meio = "";
String preferencia = "";
String detalhe = "";
String uso = "";



String serie = "";
String estado = "";



String data_obito = "";
String data_nascimento = "";
String nacionalidade = "";
String sexo = "";
String nome_da_mae = "";
String nome_do_pai = "";
String situacao_familiar = "";
String raca_cor = "";
String comentário = "";
String fonte_notificacao_obito = "";
String nascimento_pluralidade = "";
String nascimento_ordem = "";
String nascimento_seguimento = "";



String data = "";
String acuracia = "";



String key = "";
String data_inicio = "";
String data_fim = "";
String linha_endereco = "";
String bairro = "";
String distrito = "";
String codigo_municipio = "";
String estado = "";
String CEP = "";
String caixa_postal = "";
String pais = "";
String tipo = "";



String key = "";
String CTPS = "";
String certidao = "";
String titulo_eleitoral = "";
String vinculo = "";
String designacao = "";
String area = "";
String emissor = "";
String data = "";
String tipo = "";



String key = "";
String endereco[] = "";
String dado_demografico = "";
String comunicacao[] = "";
String nome[] = "";
String identificador[] = "";
String vinculo[] = "";



String ordem = "";
String linha = "";



String municipio = "";
String relacionamento = "";
String data_inicio = "";
String data_fim = "";


    public static void criarCadastro() {

//        Individuo individuoii = new Individuo();
//        individuoii = solicitarInformacaoUser();

        Certidao crtd = new Certidao();
        crtd.setTipo("Nascimento");
        crtd.setCartorio("Cartorio II");
        crtd.setLivro("Primeiro");
        crtd.setFolha(21);
        crtd.setTermo("Oitavo");

        MongoClient mongoClient = null;

        MongoClientURI uri = new MongoClientURI("mongodb://beatriz:123qwe@ds247690.mlab.com:47690/cadastro");
        MongoClient cli = new MongoClient(uri);
        MongoDatabase db = cli.getDatabase(uri.getDatabase());

        MongoCollection<Document> user =  db.getCollection("test");
        MongoCursor<Document> cursor = user.find().iterator();

        Document novoUser = new Document("crtd", Certidao.class);
        user.insertOne(novoUser);
    }