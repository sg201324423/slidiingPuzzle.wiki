
# Introduction

SlidingPuzzle is a very simple game using numbers. Size of puzzle is 4*4. By moving piece of puzzle next to blank(#), you have to complete puzzle ordered. If you comopleted, the game is over.

# Roadmap
## 1. Development Planning
![](https://github.com/sg201324423/slidiingPuzzle/blob/master/%EA%B3%84%ED%9A%8D.png?raw=true)

## 2. Progress by version
![](https://github.com/sg201324423/slidiingPuzzle/blob/master/%EB%B2%84%EC%A0%84.png?raw=true)

# View points of Developer

## 1. Initialize game board

* Using random function, make 4*4 board.

		srand(time(NULL));
	
		for (i = 0; i<4; i++) {
			for (j = 0; j<4; j++) {
				do {
					randomNum = rand() % 16;
				} while (isExisted[randomNum]);
				isExisted[randomNum] = true;
				if (randomNum == 0) randomNum = 16;
				slidingPuzzle[i][j] = randomNum;
			}
		}


## 2. Print out puzzle can be moved 

* Print out puzzle next to blank(#).


		if (!isSelected) {
			printPuzzle();
			for (i = 0; i<4; i++) {
				for (j = 0; j<4; j++) {
					if (slidingPuzzle[i][j] == 16) {
						coord_x = i;
						coord_y = j;
					}
				}
			}
	
			if (coord_x != 0) {
				temp[0] = slidingPuzzle[coord_x - 1][coord_y];
			}
			if (coord_y != 0) {
				temp[1] = slidingPuzzle[coord_x][coord_y - 1];
			}
			if (coord_x != 3) {
				temp[2] = slidingPuzzle[coord_x + 1][coord_y];
			}
			if (coord_y != 3) {
				temp[3] = slidingPuzzle[coord_x][coord_y + 1];
			}

			for (i = 0; i<4; i++) {
				if (temp[i] != 0)cnt++;
			}

			list = (int*)malloc(sizeof(int)*cnt);

			for (j = 0; j<4; j++) {
				if (temp[j] != 0) {
					list[k] = temp[j];
					k++;
				}
			}

			while (!isListVal) {
				printf("Select from ");
				for (i = 0; i<cnt; i++) {
					printf("%d ", list[i]);
					if (i<cnt - 1)    printf(",");
				}
				printf("->  ");
				scanf("%d", &selectedVal);
				for (i = 0; i<cnt; i++) {
					if (list[i] == selectedVal) isListVal = true;
				}
			}
			isSelected = true;
			free(list);
		}


		else {
			for (i = 0; i<4; i++) {
				for (j = 0; j<4; j++) {
					if (slidingPuzzle[i][j] == selectedVal) {
						temp_x = i;
						temp_y = j;
					}
				}
			}
			tempVal = slidingPuzzle[coord_x][coord_y];
			slidingPuzzle[coord_x][coord_y] = slidingPuzzle[temp_x][temp_y];
			slidingPuzzle[temp_x][temp_y] = tempVal;
			isSelected = false;
		}




## 3. Check whether the puzzle is completed

		for (i = 0; i<4; i++) {
			for (j = 0; j<4; j++) {
				if (slidingPuzzle[i][j] != (j + 1) + (4 * i)) {
					return false;
				}
			}
		}
		return true;



## 4. Printout current puzzle view

	system("clear");


		for (i = 0; i<4; i++) {
			for (j = 0; j<4; j++) {
				puzzle_content = slidingPuzzle[i][j];
				if (puzzle_content == 16)
					printf("#\t");

				else printf("%d\t", puzzle_content);
			}
			printf("\n");
		}


