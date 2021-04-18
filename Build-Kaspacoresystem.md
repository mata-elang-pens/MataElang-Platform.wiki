[Back](https://github.com/mata-elang-pens/MataElang-Platform/wiki)

1. Make sure you have already installed JDK 8/openJDK 8, [Scala-SBT](https://www.scala-sbt.org/).

2. Clone the KaspaCoreSystem repository, then navigate the terminal to that directory.
   ```
   $ git clone https://github.com/mata-elang-pens/KaspaCoreSystem.git && cd KaspaCoreSystem
   ```

3. Change the value in `src/main/resources/application.conf` to match your environment.
 
4. Also change the MongoDB IP from 127.0.0.1 to your IP in `src/main/scala/me/mamotis/kaspacore/jobs/DataStream.scala`.
 
5. Run these command from KaspaCoreSystem directory:
   ```
   $ sbt assembly
   ```

6. Copy `target/scala-2.11/KaspaCore-assembly-0.1.jar` file to the defense center server.

[Back](https://github.com/mata-elang-pens/MataElang-Platform/wiki)