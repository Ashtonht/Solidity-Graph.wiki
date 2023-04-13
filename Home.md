# Graph Neural Network Results Storage Smart Contract

## Overview
This smart contract provides a simple mechanism to store and retrieve the results of Graph Neural Network (GNN) computations. It does not perform GNN computations on the Ethereum blockchain. Instead, it serves as a storage for GNN results generated off-chain, allowing users to access the stored results using a unique identifier.


## Contract Details
The contract consists of a mapping gnnResults, an event ResultStored, and two functions: storeResult and getResult.


## Mapping
gnnResults: A mapping that stores GNN results as strings, where the keys are unique query identifiers of type uint256.

**### Event**
ResultStored: An event that is emitted when a GNN result is stored. It includes the queryId and the address of the user who stored the result.

## Functions
`function storeResult(uint256 queryId, string memory result) public`

Stores the result of a GNN computation. It requires a unique queryId and the result as a string. If a result is already stored with the same queryId, the function will revert with an error message. Upon successful storage, the ResultStored event is emitted.


getResult
`function getResult(uint256 queryId) public view returns (string memory)
`

Retrieves the GNN result associated with the given queryId. If no result is associated with the queryId, the function will revert with an error message. Otherwise, it returns the stored result as a string.


## Usage
1. Deploy the smart contract to the Ethereum blockchain using a development environment like Remix, Truffle, or Hardhat.

2. Perform GNN computations off-chain using a deep learning framework like TensorFlow or PyTorch. Convert the results into a string format, suitable for storage on the blockchain.

3. Call the storeResult function with a unique queryId and the GNN result string. This will store the result on the blockchain, and the ResultStored event will be emitted.

4. To retrieve a stored GNN result, call the getResult function with the corresponding queryId. This will return the result string if it exists or revert with an error message if it does not.