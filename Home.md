## Criação dos datasets
Primeiro criei manualmente dois datasets, um com descrições de redes a serem criadas no mininet e outro com os comandos associados à criação das redes descritas. No notebook https://colab.research.google.com/drive/1sbRNXUqAzPwKEjMiY4whqyKTARxc0S5l?usp=sharing eu criei o dataset final, após combinar os dois primeiros datasets usei a função convert_to_format para colocar tudo em um formato de prompt, esse dataset final formatado permite o fine-tuning do modelo Llama 2 7B.   

## Fine-tuning
O método QLoRA foi o escolhido para o fine-tuning por usar menos VRAM e por ser um método menos computacionalmente intensivo. O fine-tuning foi feito no notebook https://colab.research.google.com/drive/1wXX4cH_hiQuVvaHGQatoJUDX8dpbIj8X?usp=sharing. O resultado desse notebook pode ser encontrado em https://drive.google.com/file/d/1jQ7nrhkn6YRn5eFuiMzhVr_pKoWYSL6m/view?usp=drive_link.
### QLora

## Servidor Flask + Uso do modelo fine-tuned
Notebook do Google Colab onde crio um servidor Flask com a ajudo do Ngrok, uso esse servidor para entregar os comandos de criação de redes no Mininet gerados pelo modelo fine-tuned após requisições do código local, que envia o texto reconhecido da fala do usuário como parâmetro na url: https://colab.research.google.com/drive/19O1M6D9T5vVxEHKUZfuxFMp8JIZban7G?usp=sharing

