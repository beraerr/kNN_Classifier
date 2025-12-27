# k-Nearest Neighbors Classifier

A Java implementation of the k-NN classification algorithm. This project includes two different approaches to the same problem - one using traditional imperative programming, and another using Java's Stream API.

## What is k-NN?

The k-Nearest Neighbors algorithm is one of the simplest machine learning algorithms out there. The idea is straightforward: given a new data point, look at the k closest points in your training set and let them "vote" on what class the new point belongs to. The class with the most votes wins.

The "closeness" is typically measured using Euclidean distance, which is just the straight-line distance between two points in n-dimensional space.

### Why k-NN works

The algorithm relies on a simple assumption: similar things tend to be close together. If you're trying to classify a flower and all its nearest neighbors in your training data are Iris-setosa, chances are your flower is also Iris-setosa.

### Choosing k

The value of k matters:
- Too small (like k=1) makes the classifier sensitive to noise and outliers
- Too large and you start including points that aren't really "neighbors" anymore
- A common starting point is k = sqrt(n) where n is the size of your training set

Odd values of k are preferred for binary classification to avoid ties.

## Project Structure

```
src/
├── ModernApproach/     # Stream-based implementation
│   ├── Main.java
│   ├── KnnPredictor.java
│   ├── LoadCsvFile.java
│   └── Vector.java
└── PrimitiveApproach/  # Traditional implementation
    ├── Main.java
    ├── KnnClassifier.java
    ├── LoadDataFileCSV.java
    └── Vector.java
```

### The Two Approaches

**PrimitiveApproach** uses arrays and a partial selection sort to find the k nearest neighbors. It's more verbose but shows each step explicitly. The voting mechanism is also done manually by tracking unique labels and their counts.

**ModernApproach** does the same thing using Java Streams. The code is more concise - distances are computed and sorted in a pipeline, and voting is done with `groupingBy` and `counting` collectors. It's functionally equivalent but reads differently.

Both produce the same results. The primitive version might be easier to follow if you're new to the algorithm, while the modern version shows how functional programming can express the same logic more declaratively.

## Datasets

The `data/` directory includes:

- **Iris dataset** - The classic. 150 samples of iris flowers with 4 features (sepal length, sepal width, petal length, petal width) and 3 classes (setosa, versicolor, virginica).

- **WDBC dataset** - Wisconsin Diagnostic Breast Cancer data. 30 features computed from digitized images of breast mass, classifying tumors as malignant (M) or benign (B).

Each dataset has a training file and a test file.

## Usage

Compile and run from the project root:

```bash
# Compile
javac -d out src/ModernApproach/*.java
# or
javac -d out src/PrimitiveApproach/*.java

# Run
java -cp out ModernApproach.Main <k> <training-file> <test-file>
# or
java -cp out PrimitiveApproach.Main <k> <training-file> <test-file>
```

Example with the Iris dataset:
```bash
java -cp out ModernApproach.Main 3 data/iris.data data/iris.test.data
```

The program will:
1. Load the training and test data
2. Calculate and print the accuracy on the test set
3. Enter interactive mode where you can input vectors to classify

To classify a new sample, enter comma-separated values matching the feature count of your dataset:
```
5.1,3.5,1.4,0.2
```

Type `quit` to exit.

## Notes

- The algorithm's time complexity is O(n) for each prediction, where n is the training set size. For large datasets, this becomes slow. There are optimized data structures (like KD-trees) that can speed this up, but they're not implemented here.

- No feature normalization is done. If your features have very different scales, the ones with larger ranges will dominate the distance calculation. For the included datasets this isn't a major issue, but for other data you might want to normalize first.

- This is a learning project. For production use, you'd want to use established libraries like Weka, scikit-learn, or similar.

