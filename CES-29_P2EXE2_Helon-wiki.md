
Vulnerabilidades: 
•	Possível Buffer Overflow, uma vez que não se confere o que se recebe em String FILENAME. Neste caso, poderia haver uma entrada tão grande que a RAM do computador que roda a classe fique cheia.
•	Não são efetuadas verificações no nome do ficheiro para evitar caracteres problemáticos. Se um invasor soubesse que esse código estava em um programa usado para criar ou renomear arquivos que mais tarde seriam usados em um script ou processo automatizado de algum tipo, o invasor poderia escolher determinados caracteres no nome do arquivo de saída para confundir o processo posterior com propósitos maliciosos .
•	Variáveis declaradas e instanciadas com null para depois serem implementadas (br e fr)
•	Uso de Scanner(System.in), que captura algo da linha de comando (ou de arquivo especificado) pode fazer com que haja um code injection.
•	Se o primeiro caractere não for ‘R’ ele faz com que se escreve no arquivo. Não se deve verificar se estar errado e sim se está certo.
•	Em linha = _console.nextLine(); não há verificação do que será escrito.
