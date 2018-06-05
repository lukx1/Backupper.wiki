Interakce mezi třídamy jsou založeny na procesu zahájeným odesláním Task Request na server, který odpoví Taskami k vykonání. TaskHandler má za úkol rozložit tyto data a přeposlat je na zvolená místa. BackupFactory vytváří samotný zálohovací objekt přičmž TimedBackup pouze spouští výstup z BackupFactory. Toto znamená že není nutno se starat o to kdy má záloha proběhnout, jelikož toto je kontrolováno TimedBackup objektem.

# Rozložení
![Tasks](https://github.com/lukx1/Backupper/blob/master/docs/TaskDiagram.png) 