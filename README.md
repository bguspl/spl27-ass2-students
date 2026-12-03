# SPL 2027 Assignment 2: Synapse

<p align="center">
  <img src=".github/banner.png" alt="Worker threads on a conveyor belt of tasks; the tired worker waits while the main thread calls notifyAll()" width="720">
</p>

Synapse is a multi-threaded engine that evaluates and trains small neural
networks. All arithmetic runs on a thread pool that you implement with Java's
built-in monitors.

The full specification is in the assignment PDF on Moodle.

## Getting started

1. Choose **Use this template** → **Create a new repository**, and make it
   **private**. Do not fork this repository: a fork of a public repository is
   public.
2. Clone your new repository and open it in VS Code with
   **Dev Containers: Reopen in Container**, or work in the CS labs.
3. Build and run:

   ```
   mvn clean package
   java -jar target/synapse-1.0.jar <threads> <input> <output> <log>
   ```

`examples/` contains the XOR inputs with their expected output and log files,
and `digits_train.json`, the input of the measurements in the report.
