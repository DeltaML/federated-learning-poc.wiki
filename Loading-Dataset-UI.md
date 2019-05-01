This UI allows the user of this framework to train models using a partitioned dataset.
This partitioned dataset must consist in a different file for each partition.
Each file should represent the data that each data owner has in his device, and wants to use to help train a certain model in a federated scheme.

## Loading the dataset
First, in order to load a dataset, we should click the button at the center of the page.
![](https://raw.githubusercontent.com/DeltaML/federated-learning-poc/doc/ui/doc_resources/load_data_page.png)


Second, after clicking the button, a file input dialog will appear. Then we have to select the file that we want to load as dataset to be used by the *data_owner* and click _open_.
![](https://raw.githubusercontent.com/DeltaML/federated-learning-poc/doc/ui/doc_resources/load_data_input.png)

## How it works
After loading the dataset clicking the buton and selecting the file, the UI sends a request to the backend, the *data_owner* API. This backend, then stores the file in the filesystem of the device (when testing with docker-compose, the device will be the data_owner container), inside the directory `./dataset/` with the name `data.csv`. Later the *data_owner* can use that data to train a local model if requested by the *federated_trainer*.
![](https://raw.githubusercontent.com/DeltaML/federated-learning-poc/doc/ui/doc_resources/ui-seq.png)

