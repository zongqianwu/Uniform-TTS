# Mitigating Strategy-Selection Bias in Reasoning for More Effective Test-Time Scaling

This is the official implementation of `Mitigating Strategy-Selection Bias in Reasoning for More Effective Test-Time Scaling`. (Coming soon to ArXiv)

## Installation
Make sure you have Python>=3.8 installed on your machine.
```
pip install torch==1.8.2+cu111 torchtext==0.9.2 -f https://download.pytorch.org/whl/lts/1.8/torch_lts.html
pip install -r requirements.txt
```

## Set your OpenAI API key
```
client = OpenAI(
    api_key="YOUR OPENAI API KEY"
)
```

## Quick Start

### Uniform-C-Z
```
PYTHONIOENCODING=utf-8 python Uniform-C-Z.py --dataset=aime24 --limit_dataset=0 > D:/Log/aime24_Uniform-C-(Z)_4omini_4per_1.log 2>&1
```

### Uniform-C-F
```
PYTHONIOENCODING=utf-8 python Uniform-C-F.py --dataset=aime24 --limit_dataset=0 > D:/Log/aime24_Uniform-C-(F)_4omini_4per_1.log 2>&1
```


### Note
This code builds upon the test-time scaling mechanism with modifications designed to mitigate the issue of strategy-selection bias observed in prior work. In our implementation, the sampling budget is set to 64, and the evaluation is primarily conducted on two baseline models, GPT-4o-mini and GPT-4.1-mini. Due to the sampling constraints imposed by the OpenAI interface, which does not allow excessively large values, the 64 samples are obtained through four separate runs, each producing a log file. Specifically, each log contains four strategies, with each strategy sampling four reasoning paths, resulting in 16 paths per log. By merging the four logs, we obtain the complete set of 64 samples.

The merging code is provided in the file **LogMerging-and-MetricCalculation.ipynb**, and several experimental logs are included in the **Log** directory for reference.

Here, Uniform-C-F denotes the few-shot setting, while Uniform-C-Z denotes the zero-shot setting. The code is still under active development, and some modules described in the paper have not yet been fully integrated. We kindly ask for your understanding if certain parts appear unclear or difficult to interpret.


*****************************


Coming soon to ArXiv...
