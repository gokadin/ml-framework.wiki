# Steps for training the mnist digits dataset

## Clone the repo

`git clone https://github.com/gokadin/ml-framework`

## Run the default network

Go into the project root directory and run:
```
make compile
```

You're done!

The default network is training the mnist dataset on the CPU with the following configuration:

* **784** (inputs) x **128** (relu) x **10** (softmax) topology
* **3** epochs
* cross-entropy loss function
* batch size of **1000**