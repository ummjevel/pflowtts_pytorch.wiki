# Install

### when calculate normalization statistics

matcha-tts is using -e install mode and setup.py but pflowtts_pytorch is setup.py for only monotonic alignment installation. 

so if you use matcha-tts's setup.py and pyproject.toml, you can use data/filelists/ljspeech*.txt(tacotron one) file without modification.

if you want to use just same file with tacotron one, execute like this in pflowtts_pytorch folder:

```
python pflow/utils/generate_data_statistics.py -i ljspeech.yaml
```

### ImportError

##### : cannot import name 'cached_download' from 'huggingface_hub' (/opt/conda/lib/python3.10/site-packages/huggingface_hub/__init__.py)

check the version with pip show. if the version is 0.26.2, change into 0.25.0

```
pip show huggingface_hub
pip uninstall huggingface_hub -y
pip install huggingface_hub==0.25.0
```

![image](https://github.com/user-attachments/assets/a209e88a-1610-4f46-9531-659f5f4481c1)

ref : https://github.com/easydiffusion/easydiffusion/issues/1851
