# SimpleCounter2.sol
Base - Smart Contract Deployed by Remix SimpleCounter2.sol
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract SimpleCounter2 {
    uint public count;

    function add(uint _value) public {
        count += _value;
    }
}
