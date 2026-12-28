# Traffic Monitor

Conta os veículos que entram e saem de um cruzamento num vídeo gravado. O YOLO detecta carros, motos, ônibus e caminhões, o ByteTrack acompanha cada um entre os quadros, e linhas traçadas sobre as vias mostram por onde cada veículo entrou e por onde saiu.

## Rodando

```bash
pip install -r requirements.txt
python main.py --video cruzamento.mp4 --start-datetime "2024-01-15 14:30:00"
```

O vídeo aparece numa janela com as detecções, as trajetórias e as linhas desenhadas; `q` encerra antes do fim. O modelo, `yolo11n.pt` por padrão, é baixado na primeira execução.

| Opção | Padrão | Significado |
| ----- | ------ | ----------- |
| `--video` | | O vídeo a ser lido. |
| `--start-datetime` | | Quando a gravação começou, como `AAAA-MM-DD HH:MM:SS`. Cada cruzamento é datado a partir dela. |
| `--lines` | quatro linhas para um cruzamento de exemplo | As linhas de contagem, como `NOME:x1,y1:x2,y2` em pixels. |
| `--model` | `yolo11n.pt` | O modelo YOLO. |
| `--conf` | `0.35` | A confiança mínima para uma detecção contar. |
| `--output-dir` | `output` | Onde os relatórios são gravados. |
| `--output-video` | desligado | Também salva o vídeo anotado. |

## Contagem

Uma linha registra um cruzamento pelo lado para onde o centro do veículo passa: atravessar num sentido é uma entrada e no outro é uma saída, então a ordem dos dois pontos da linha define o sentido dela. A primeira entrada de um veículo começa o trajeto dele, e a saída seguinte o completa. Um veículo não é contado de novo na mesma linha por 5 segundos, para que o rastreamento oscilando sobre a linha não o conte duas vezes.

## Relatórios

No fim, os totais são exibidos e dois arquivos são gravados na pasta de saída:

- um relatório em JSON com as entradas e saídas por linha, os totais por tipo de veículo e todos os trajetos;
- um CSV com uma linha por veículo rastreado: o tipo, por onde e quando entrou e saiu, e a situação.

## Licença

MIT. Veja [LICENSE](LICENSE).