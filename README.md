
Shor's Algorithm Using Quantum Programming Language (QPL)

An implementation of Shor's quantum factoring algorithm using a custom-designed Quantum Programming Language (QPL) built on top of Java.

Overview

This project explores the implementation of quantum computing concepts in a classical computing environment through the development of a custom programming language.

The primary objective was to design and implement a language capable of expressing quantum behaviour and using it to implement Shor's Algorithm on a classical computer.

The project includes a custom language compiler developed in Java, allowing quantum-inspired operations to be expressed and processed within a classical system.

Developed in collaboration with Professor Michael Winter.

Key Features

- Custom Quantum Programming Language: Designed a domain-specific language to express quantum computing operations.
- Compiler Development: Implemented a language compiler using Java.
- Quantum Behaviour Simulation: Explored the representation and execution of quantum behaviour on classical computing systems.
- Shor's Algorithm: Applied the custom language to implement Shor's integer factorization algorithm.
- Parsing: Integrated the JParsec parsing library to support language processing.

Technology Stack

Technology| Purpose
Java| Compiler implementation
JParsec| Language parsing
QPL| Custom quantum programming language
Java JRE| Runtime environment

Architecture

The project follows a compiler-based architecture:

1. Source Language: Quantum operations and algorithm instructions are expressed using QPL.
2. Parsing: The source code is processed using the JParsec parsing library.
3. Compilation: The Java-based compiler processes the language instructions.
4. Execution: The compiled representation is processed within a classical computing environment.

Project Structure

Shors-Algorithm-with-QPL/
│
├── src/
│   └── Java source code
│       └── Main.java
│
├── ShorQ.qpl
│   └── Shor's Algorithm implementation
│
└── README.md

Getting Started

Prerequisites

- Java Runtime Environment (JRE)
- Java Development Kit (JDK), if compiling from source

Installation

Clone the repository:

git clone https://github.com/fahad-ansar/Shors-Algorithm-with-QPL.git

Navigate to the project directory:

cd Shors-Algorithm-with-QPL

Running the Project

Navigate to the source directory:

cd src

Run the main Java entry point:

java Main

The original project instructions specify running "Main.java" from the "src" directory.

Research and Learning Objectives

This project explores several important areas of computer science:

- Quantum computing fundamentals
- Domain-specific language design
- Compiler construction
- Programming language parsing
- Classical simulation of quantum behaviour
- Quantum algorithms and integer factorization

Parser Dependency

The project uses JParsec for parsing.

Repository: https://github.com/jparsec/jparsec

Development Context

Developed as a collaborative academic project with Professor Michael Winter.

The project investigates how quantum programming concepts can be represented and processed using conventional programming languages and classical computing infrastructure.

Project Status

Academic implementation and exploration of a custom quantum programming language for expressing and executing Shor's Algorithm in a classical environment.

Repository

"Shor's Algorithm with QPL – GitHub" (https://github.com/fahad-ansar/Shors-Algorithm-with-QPL)
