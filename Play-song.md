```
package com.company;

import javazoom.jl.player.Player;
import java.io.FileInputStream;


public class Main {

    public static void main(String[] args) {

        try {
            FileInputStream fis = new FileInputStream("C:\\Users\\Lex\\Desktop\\Familiar.mp3");
            Player playMp3 = new Player(fis);

            playMp3.play();

        } catch(Exception e) {
            System.out.println(e);
        }

    }
}
```

