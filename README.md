# Message-Board
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;

contract MessageBoard {
    string public message;
    address public lastPoster;

    event NewMessage(address indexed poster, string newMessage);

    function postMessage(string memory _message) external {
        message = _message;
        lastPoster = msg.sender;
        emit NewMessage(msg.sender, _message);
    }
}
