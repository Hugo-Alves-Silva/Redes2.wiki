# Mininet
O Mininet é um emulador de rede, cria redes com hosts, switches, controladores e enlaces virtuais. O Mininet cria uma rede virtual realística rodando no kernel Linux. Mininet possui linha de comando própria (Command Line Interface - CLI) e APIs, que permitem a criação de rede e serviços. O Mininet é uma ferramenta útil de desenvolvimento, aprendizado e pesquisa que pode rodar em computadores comuns. O Mininet é ideal para experimentos com OpenFlow e Redes Definidas por Software (Software Defined Networks – SDN). As principais limitações das redes emuladas no Mininet referem-se à capacidade do computador em que o mininet esteja instalado e o fato do Mininet não rodar aplicações que não sejam compatíveis com Linux.

# Criação dos datasets
Primeiro criei manualmente dois datasets, um com descrições de redes a serem criadas no Mininet e outro com os comandos associados à criação das redes descritas. No notebook https://colab.research.google.com/drive/1sbRNXUqAzPwKEjMiY4whqyKTARxc0S5l?usp=sharing eu criei o dataset final, após combinar os dois primeiros datasets usei a função convert_to_format para colocar tudo em um formato de prompt, esse dataset final formatado permite o fine-tuning do modelo Llama 2 7B.   

# Fine-tuning
O método QLoRA foi o escolhido para o fine-tuning por usar menos VRAM e por ser um método menos computacionalmente intensivo. O fine-tuning foi feito no notebook https://colab.research.google.com/drive/1wXX4cH_hiQuVvaHGQatoJUDX8dpbIj8X?usp=sharing. O resultado desse notebook pode ser encontrado em https://drive.google.com/file/d/1jQ7nrhkn6YRn5eFuiMzhVr_pKoWYSL6m/view?usp=drive_link.
## QLoRA = Quantization + LoRA
### Quantization
O modelo pré-treinado é quantizado para 4-bit NormalFloat (NF4), os pesos são desquantizados somente quando são necessários para os cálculos do Foward Pass e da Backpropagation. Os cálculos são feitos em 16-bit float.
### Low-Rank Adaptation (LoRA)
É um tipo de Parameter-efficient Fine-tuning (PEFT), foi introduzido por um time de pesquisadores da Microsoft em 2021, é diferente de Full-parameter Fine-tuning onde todos os parâmetros do modelo são treinados. Guarda as alterações dos pesos em vez de atualizá-los diretamente. Decompõe as grandes matrizes de mudança de pesos em matrizes menores que contêm os “parâmetros treináveis”. Todos os outros parâmetros não são modificados durante o treinamento, somente os parâmetros dessas matrizes menores são modificados, diminuindo significativamente a quantidade de cálculos necessários durante o treinamento.  

# Servidor Flask + Uso do modelo fine-tuned
Criei no notebook https://colab.research.google.com/drive/19O1M6D9T5vVxEHKUZfuxFMp8JIZban7G?usp=sharing um servidor Flask com a ajuda do Ngork, que permite que notebooks do Google Colab sejam acessíveis através de urls geradas aleatoriamente, uso esse servidor para entregar os comandos de criação de redes do Mininet, gerados pelo modelo fine-tuned após requisições do main.py que roda localmente e envia o texto reconhecido da fala do usuário como parâmetro na url. Um vídeo demonstrando o funcionamento do sistema pode ser encontrado em https://drive.google.com/drive/u/1/folders/1KZRudWDnDOL1ny5P3_WpeWCTP-hmfpNT.

# Referências
* https://www.gta.ufrj.br/~silverio/Oficina%20Minicurso%20Roteamento%20por%20Segmentos.pdf
* https://www.entrypointai.com/blog/lora-fine-tuning/
* https://medium.com/@zahmed333/qlora-black-boxed-a-brief-summary-b9cf6386473a
* https://ngrok.com/docs/how-ngrok-works/
* https://arxiv.org/abs/2305.14314
* https://arxiv.org/abs/2106.09685