## RepPad-ENS

We provide implementations of the two most representative sequential recommendation models, GRU4Rec and SASRec.

## Run the Code

Go to the `src` folder in the `SASRec` or `GRU4Rec` directory, then run the following commands.

GRU4Rec:
```
python main.py --data_name=Toys_and_Games --aug_type=1 --model_idx=1 --neg_seq_num=5
python main.py --data_name=Beauty --aug_type=1 --model_idx=1 --neg_seq_num=5
python main.py --data_name=Sports_and_Outdoors --aug_type=1 --model_idx=1 --neg_seq_num=2
python main.py --data_name=Yelp --aug_type=1 --model_idx=1 --neg_seq_num=6
python main.py --data_name=Home --aug_type=1 --model_idx=1 --neg_seq_num=4
```

SASRec:
```
python main.py --data_name=Toys_and_Games --aug_type=1 --model_idx=1 --neg_seq_num=4
python main.py --data_name=Beauty --aug_type=1 --model_idx=1 --neg_seq_num=4
python main.py --data_name=Sports_and_Outdoors --aug_type=1 --model_idx=1 --neg_seq_num=3
python main.py --data_name=Yelp --aug_type=1 --model_idx=1 --neg_seq_num=5
python main.py --data_name=Home --aug_type=1 --model_idx=1 --neg_seq_num=3
```

## Large-Scale Datasets

We verified the effectiveness of our method on two large-scale datasets. 
Place the pkl data file in the `data` directory. Go to the `src` folder in the `SASRec` or `GRU4Rec` directory, then run the following commands.

GRU4Rec:
```
python main.py --data_name=Yelp-L --aug_type=1 --model_idx=1 --neg_seq_num=6
python main.py --data_name=YooChoose --aug_type=1 --model_idx=1 --neg_seq_num=4
```

SASRec:
```
python main.py --data_name=Yelp-L --aug_type=1 --model_idx=1 --neg_seq_num=5
python main.py --data_name=YooChoose --aug_type=1 --model_idx=1 --neg_seq_num=4
```


## Data Processing

We added two preprocessing scripts under `Data Processing` for converting raw interaction files into the format used by this repository:

- `Data Processing/inter2csv.py`: reads `.inter` files, applies k-core filtering, and exports a processed `.csv` file.
- `Data Processing/csv2txt_pureid.py`: remaps user/item IDs and converts the processed `.csv` file into the final `.txt` sequence format for training.

You can update the input/output file names in each script (e.g., `data_file`, `file_name_out`, `dataset`, `date_file_name`) and then run them in order:

```bash
python "Data Processing/inter2csv.py"
python "Data Processing/csv2txt_pureid.py"
```

## Acknowledgement
 - Training pipeline is implemented based on [CoSeRec](https://github.com/YChen1993/CoSeRec).
 - SASRec model are implemented based on [RecBole](https://github.com/RUCAIBox/RecBole). 

Thanks them for providing efficient implementation.


## Reference

Please cite our paper if you use this code.
```

```
