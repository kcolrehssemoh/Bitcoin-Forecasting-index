## 📖 Table of Contents

  * [Requirements](#-requirements)
  * [Usage](#-usage)
    * [Data](#data)
    * [Config](#config)
    * [Train New Model](#train-new-model)
    * [Evaluate Model](#evaluate-model)
    * [Predict Next Day Price](#predict-next-day-price)
  * [Results](#-results)
  * [Citation](#-citation)
  * [Where to Ask for Help](#-where-to-ask-for-help)

## 🔧 Requirements

To install the requirements, you can use:

```
pip install -r requirements.txt
```

<p align="justify" > 
If you have difficulties installing <code>mamba_ssm</code>, please follow the instructions in <a href="https://github.com/state-spaces/mamba">its GitHub repository</a>.
</p>

## 💡 Usage

### Data

<p align="justify" > 
You can find the processed data that we use in <a href="./data/2018-09-17_2024-09-16_86400">here</a>. If you want to use another data configuration, you should change the configuration in <a href="./configs/data_configs/mode_1.yaml">the data config file</a>. Note that the <code>data_path</code> should point to the raw data file with a similar format to <a href="./data/one_day_pred.csv">this</a>.
</p>


### Config
<p align="justify" > 
If you want to use additional features other than Open, Close, High, Low, Timestamp, and Volume, you should specify a list called <code>additional_features</code> in your data and training configuration files. Note that your raw data file should have these features. 
</br>
If you want to change the time resolution, you should change the <code>date_format</code> in your data configuration file and also set <code>jumps</code> to your desired resolution in seconds. Note that your raw data dates and your start and end dates in the data configuration should follow the new date format.
</p>


### Train New Model
To train a model, use the following: 

```
python3 scripts/training.py --config CONFIG_NAME
```
<p align="justify" > 
Here, <code>CONFIG_NAME</code> is the name of a config file in <a href="configs/training/">the training config folder</a> without its extension. For example, to train CryptoMamba with volume you can run the following command:
</p>

```
python3 scripts/training.py --config cmamba_v
```

### Evaluate Model

To evaluate a model, run this command:
```
python scripts/evaluation.py --config CONFIG_NAME --ckpt_path PATH_TO_CHECKPOINT
```

To run the trading simulation, you can use the following command:

```
python scripts/simulate_trade.py --config CONFIG_NAME --ckpt_path PATH_TO_CHECKPOINT --split SPLIT_NAME --trade_mode TRADE_ALGORITHM
```

Where `SPLIT_NAME` is `train`, `val`, or `test` and `TRADE_ALGORITHM is` `smart` or `vanilla` or `smart_w_short`.

### Predict Next Day Price
<p align="justify" > 
We also have a script to predict the next day's price and trade suggestions by providing the prices of its previous days. You have to create a <code>csv</code> file similar to [this](data/one_day_trade.csv) and use this command:
</p>

```
python scripts/one_day_pred.py --config CONFIG_NAME --ckpt_path PATH_TO_CHECKPOINT --date DATE
```

If you don't provide a value for `DATE`, the code automatically predicts one day after the last day that is in the file.
