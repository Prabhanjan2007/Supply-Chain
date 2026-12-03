# Aim:
To develop a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
# Algorithm:
The manufacturer records product creation details on-chain.


The product moves through different supply chain checkpoints.


The ownership of the product can be transferred securely.


Buyers can verify the product’s authenticity.


# Program:
```
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract LuxurySupplyChain {
    struct Product {
        string name;
        address currentOwner;
        bool verified;
    }

    mapping(uint256 => Product) public products;

    event ProductRegistered(uint256 productId, string name);
    event OwnershipTransferred(uint256 productId, address newOwner);

    function registerProduct(uint256 productId, string memory name) public {
        require(products[productId].currentOwner == address(0), "Product already registered");
        products[productId] = Product(name, msg.sender, true);
        emit ProductRegistered(productId, name);
    }

    function transferOwnership(uint256 productId, address newOwner) public {
        require(products[productId].currentOwner == msg.sender, "Not the owner");
        products[productId].currentOwner = newOwner;
        emit OwnershipTransferred(productId, newOwner);
    }

    function verifyProduct(uint256 productId) public view returns (string memory, address, bool) {
        Product memory p = products[productId];
        return (p.name, p.currentOwner, p.verified);
    }
}
```
# Expected Output:
A luxury good (e.g., a Rolex watch) is registered on-chain.


Ownership is transferred at every checkpoint.


Buyers can check the authenticity before purchasing.


# High-Level Overview:
Helps prevent counterfeit luxury goods.

Teaches real-world supply chain use cases.


# OUTPUT :

<img width="1920" height="1020" alt="Screenshot 2026-12-03 130008" src="https://github.com/user-attachments/assets/d004da59-2d49-4712-970b-7fbbfda66c83" />
<img width="1920" height="1020" alt="Screenshot 2026-12-03 130147" src="https://github.com/user-attachments/assets/68ad53be-4878-474f-96fc-d5b0560368c0" />
<img width="1920" height="1020" alt="Screenshot 2026-12-03 130232" src="https://github.com/user-attachments/assets/adfd28eb-3a2c-4634-991c-558ef759dc6e" />
<img width="1920" height="1020" alt="Screenshot 2026-12-03 130302" src="https://github.com/user-attachments/assets/cdf8a95f-a2ed-4fe5-a516-cbad34d0fee5" />



# RESULT : 

Successfully developed a smart contract that tracks the supply chain of luxury goods, ensuring authenticity.
