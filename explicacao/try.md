&#x20;try {



&#x20;           FileWriter fw=new FileWriter("minha\_playlist.txt");**(cria uma conexão entre o programa e o arquivo. Ele permite escrever dados no arquivo minha\_playlist.txt. Se o arquivo não existir, ele será criado))**



&#x20;           BufferedWriter bw= new BufferedWriter(fw);**(essa parte pega o arquivo e grava na memoria do seu computador(Memoria RAM))**





**(declaração de variável)**

**(aqui e para escrever o programa)**









&#x20;           for (Musica musica : playlist) {

&#x20;               bw.write(musica.toString());

&#x20;               bw.newLine();

&#x20;           }

**(percorre os elementos da playlist e grava eles)**



&#x20;           bw.close();

**(sempre bom fechar esses atributos)**



&#x20;           System.out.println("Arquivo salvo");

**(Mensagem de erro)**



&#x20;       }catch (IOException e){

&#x20;           System.out.println("ERRO");

&#x20;       }

**(pegou a essesao e em vez de mostrar o caminho do erro (o que poderia ser considerado uma falha de segurança) o programa mostra a mensagem ERRO essa falha e considerada uma falha gravíssima)**



&#x20;       try {

&#x20;           FileReader fr = new FileReader("minha\_playlist.txt");

&#x20;           BufferedReader br= new BufferedReader(fr);



**(Aqui e para ler o programa**)

&#x20;           String linha;

&#x20;           while ((linha=br.readLine()) != null){

&#x20;               System.out.println(linha);

&#x20;           }

(**nessa parte ele pega e fala para o sistema que enquanto existir uma próxima linha e para ele exibir**)



&#x20;           br.close();

&#x20;       }catch (IOException e){

&#x20;           System.out.println(e.getMessage());



&#x20;       }

**(o catch se trata de exessoes quando exessoes são mencionadas sempre bom lembrar dele)**



&#x20;   }



