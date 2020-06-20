# Steps for training the mnist digits dataset

## Clone the repo

`git clone https://github.com/gokadin/ml-framework`

## Prerequisites
- NVIDIA drivers
- CUDA library
- make
- Go

## Run the default network

Go into the project root directory and run:
```
make compile
```
This will generate the necessary CUDA libraries. Currently, there is no option to run on CPU only. 
Then, run the main file as normal:
```
go get -t ./...
go run main.go
```

You're done!

The default network is training the mnist dataset on the CPU with the following configuration:

* **784** (inputs) x **128** (relu) x **10** (softmax) topology
* **3** epochs
* cross-entropy loss function
* batch size of **1000**