Once installed OPENCV in RPI check with simpleGrab.cpp to ensure functioning.

Compile with:


		g++ simpleGrab.cpp -o simpleGrab `pkg-config --cflags --libs opencv`

Or:

              g++ $(pkg-config --libs --cflags opencv) simpleGrab.cpp -o simpleGrab 

run with: 

		./nameOfProg



