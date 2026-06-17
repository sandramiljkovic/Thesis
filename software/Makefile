.PHONY: dataset model clean help

help:
	@echo "Available targets:"
	@echo "  make dataset  - Download CIFAR-10 dataset"
	@echo "  make model    - Show CNN architecture summary"
	@echo "  make clean    - Remove generated files (data, weights)"

dataset:
	python3 dataset.py

model:
	python3 model.py

clean:
	rm -rf data/
	rm -f *.pth
	rm -rf __pycache__/
