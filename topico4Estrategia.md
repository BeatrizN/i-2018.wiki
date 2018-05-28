#Tópico 4 

* Escolher o Banco 
* Usar um cliente para conexão com o banco
* Montar o esquema
* Executar as operações necessárias
* Escrever o código em java que executa as operações (usar jdbc ou spring) 
  
https://robomongo.org/  
  
https://www.mongodb.com/cloud/atlas  

$ cd Downloads/  
  
$ cd mongodb-linux-x86_64-ubuntu1604-3.6.5/bin  
  
$ ./mongo  
  
MongoDB shell version v3.6.5  
  
  
200.137.195.150/32 (inclui seu endereço IP atual)  
  
$ ./mongo "mongodb+srv://integracaoaplicacoes-fhqle.mongodb.net/test" --username beatrizncsilveira  
  
123a  
  
> db  
  
> db.test.insertOne({x:1});  
  
> db.test.find();  
  
