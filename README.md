# OOP2026
### Homework1
```java
package homework;
public class Homework {
    public static void main(String[] args) {
        int i, j;

        for (i = 0; i < 10; i++) {
            for (j = 0; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }

        System.out.println();

        for (i = 0; i < 10; i++) {
            for (j = 0; j < 10 - i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }

        System.out.println();

        for (i = 0; i < 10; i++) {
            for (j = 0; j < 9 - i; j++) {
                System.out.print(" ");
            }
            for (j = 0; j <= i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }

        System.out.println();

        for (i = 0; i < 10; i++) {
            for (j = 0; j < i; j++) {
                System.out.print(" ");
            }
            for (j = 0; j < 10 - i; j++) {
                System.out.print("#");
            }
            System.out.println();
        }
    }
}

```
![Alt homework1](./img/homework1.png)

### Homework2
```java
package homework;
public class Homework {
    public static void main(String[] args) {
        int a = 0, b = 1, c;

        for (int i = 0; i < 20; i++) {
            System.out.print(a + " ");

            c = a + b;
            a = b;
            b = c;
        }
    }
}
```
![Alt homework2](./img/homework2.png)

### Homework3
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int a = 0, b = 1, c;
        double ratio;

        for (int i = 1; i <= 20; i++) {
            c = a + b;
            a = b;
            b = c;

            ratio = (double) b / a;

            System.out.println(i + "번째 황금비율: " + ratio);
        }
    }
}
```
![Alt homework3](./img/homework3.png)

### Homework4
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int i, j;

        for (i = 1; i <= 9; i++) {
            for (j = 1; j <= 9; j++) {
                System.out.print(i + " * " + j + " = " + (i * j) + "\t");
            }
            System.out.println();
        }
    }
}
```
![Alt homework4](./img/homework4.png)

### Homework5
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        double pi = 0.0;
        int sign = 1;

        for (int i = 0; i < 100000; i++) {
            pi += (double) sign / (2 * i + 1);
            sign = -sign;
        }

        pi = pi * 4;

        System.out.println("계산한 원주율: " + pi);
        System.out.println("실제 원주율: " + Math.PI);
    }
}
```
![Alt homework5](./img/homework5.png)

### Homework6
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int binomial[][] = new int[6][6];

        for (int i = 0; i < 6; i++) {
            for (int j = 0; j <= i; j++) {
                if (j == 0 || j == i) {
                    binomial[i][j] = 1;
                } else {
                    binomial[i][j] = binomial[i - 1][j - 1]
                                   + binomial[i - 1][j];
                }
            }
        }

        for (int i = 0; i < 6; i++) {
            for (int j = 0; j <= i; j++) {
                System.out.print(binomial[i][j] + " ");
            }
            System.out.println();
        }
    }
}
```
![Alt homework6](./img/homework6.png)

### Homework7
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int data[] = new int[20];

        for (int i = 0; i < 20; i++)
            data[i] = (int)(Math.random() * 100);

        for (int i = 0; i < 19; i++) {
            for (int j = 0; j < 19 - i; j++) {
                if (data[j] > data[j + 1]) {
                    int temp = data[j];
                    data[j] = data[j + 1];
                    data[j + 1] = temp;
                }
            }
        }

        for (int i = 0; i < 20; i++)
            System.out.print(data[i] + " ");
    }
}
```
![Alt homework7](./img/homework7.png)

### Homework8
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int score[][] = new int[30][5];

        for (int i = 0; i < 30; i++) {
            int sum = 0;

            for (int j = 0; j < 4; j++) {
                score[i][j] = (int)(Math.random() * 101);
                sum += score[i][j];
            }

            score[i][4] = sum;
        }

        System.out.println("번호\t국어\t영어\t수학\t과학\t총점");

        for (int i = 0; i < 30; i++) {
            System.out.print((i + 1) + "\t");

            for (int j = 0; j < 5; j++) {
                System.out.print(score[i][j] + "\t");
            }

            System.out.println();
        }
    }
}
```
![Alt homework8](./img/homework8.png)

### Homework10
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int array_count, max_value, bin_size, display_scale, hist_size;

        if (args.length != 4)
            return;

        array_count = Integer.parseInt(args[0]);
        max_value = Integer.parseInt(args[1]);
        bin_size = Integer.parseInt(args[2]);
        display_scale = Integer.parseInt(args[3]);

        hist_size = max_value / bin_size;

        int[] arr = new int[array_count];
        int[] hist = new int[hist_size];

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int)(Math.random() * max_value);
        }

        for (int i = 0; i < array_count; i++) {
            hist[arr[i] / bin_size]++;
        }

        for (int i = 0; i < hist_size; i++) {
            System.out.printf("%d~%d\t",
                    i * bin_size, (i + 1) * bin_size - 1);

            for (int j = 0; j < hist[i] / display_scale; j++) {
                System.out.print("#");
            }

            System.out.println();
        }
    }
}
```
![Alt homework10](./img/homework10.png)

### Homework11
```java
package homework;

public class Homework {
    public static void main(String[] args) {
        int array_count;

        if (args.length != 1)
            return;

        array_count = Integer.parseInt(args[0]);

        int[] arr = new int[array_count];

        for (int i = 0; i < array_count; i++) {
            arr[i] = (int)(Math.random() * 100);
        }

        System.out.print("data: ");
        for (int i = 0; i < array_count; i++) {
            System.out.print(arr[i] + " ");
        }
        System.out.println();

        double sum = 0;
        double prod = 1;
        double reciprocalSum = 0;

        for (int i = 0; i < array_count; i++) {
            sum += arr[i];
            prod *= arr[i];
            reciprocalSum += 1.0 / arr[i];
        }

        System.out.printf("arithmetic mean = %f\n",
                sum / array_count);

        System.out.printf("geometric mean = %f\n",
                Math.pow(prod, 1.0 / array_count));

        System.out.printf("harmonic mean = %f\n",
                array_count / reciprocalSum);

        for (int i = 0; i < array_count - 1; i++) {
            for (int j = 0; j < array_count - 1 - i; j++) {
                if (arr[j] > arr[j + 1]) {
                    int temp = arr[j];
                    arr[j] = arr[j + 1];
                    arr[j + 1] = temp;
                }
            }
        }

        double median;

        if (array_count % 2 == 1) {
            median = arr[array_count / 2];
        } else {
            median = (arr[array_count / 2 - 1]
                    + arr[array_count / 2]) / 2.0;
        }

        System.out.printf("median = %f\n", median);
    }
}
```
![Alt homework11](./img/homework11.png)


### Homework13
```java
package homework;

import java.util.Scanner;

public class Homework {
    public static void main(String[] args) {
        Scanner scanner = new Scanner(System.in);

        while (true) {
            String input = scanner.nextLine().trim();

            if (input.equals("exit")) {
                break;
            }

            String[] arr = input.split("\\s+");

            if (arr.length < 3 || arr.length > 7 || arr.length % 2 == 0) {
                continue;
            }

            double[] numbers = new double[4];
            String[] operators = new String[3];
            boolean valid = true;

            for (int i = 0; i < arr.length; i++) {
                if (i % 2 == 0) {
                    try {
                        numbers[i / 2] = Double.parseDouble(arr[i]);
                    } catch (NumberFormatException e) {
                        valid = false;
                        break;
                    }
                } else {
                    if (arr[i].equals("+") || arr[i].equals("-")
                            || arr[i].equals("/") || arr[i].equals("#")) {
                        operators[i / 2] = arr[i];
                    } else {
                        valid = false;
                        break;
                    }
                }
            }

            if (!valid) {
                continue;
            }

            int numberCount = arr.length / 2 + 1;
            int operatorCount = numberCount - 1;

            for (int i = 0; i < operatorCount; i++) {
                if (operators[i].equals("#") || operators[i].equals("/")) {
                    if (operators[i].equals("/") && numbers[i + 1] == 0) {
                        valid = false;
                        break;
                    }

                    if (operators[i].equals("#")) {
                        numbers[i] *= numbers[i + 1];
                    } else {
                        numbers[i] /= numbers[i + 1];
                    }

                    for (int j = i + 1; j < numberCount - 1; j++) {
                        numbers[j] = numbers[j + 1];
                    }

                    for (int j = i; j < operatorCount - 1; j++) {
                        operators[j] = operators[j + 1];
                    }

                    numberCount--;
                    operatorCount--;
                    i--;
                }
            }

            if (!valid) {
                continue;
            }

            double result = numbers[0];

            for (int i = 0; i < operatorCount; i++) {
                if (operators[i].equals("+")) {
                    result += numbers[i + 1];
                } else if (operators[i].equals("-")) {
                    result -= numbers[i + 1];
                }
            }

            System.out.println(result);
        }

        scanner.close();
    }
}
```
![Alt homework13](./img/homework13.png)

### Homework14
```java
package homework;

public class Numbers {
    int num[];

    Numbers(int num[]) {
        this.num = num;
    }

    double getTotal() {
        double sum = 0;

        for (int i = 0; i < num.length; i++) {
            sum += num[i];
        }

        return sum;
    }

    double getArithmaticMean() {
        if (num.length == 0) return 0;
        return getTotal() / num.length;
    }

    double getHarmonicMean() {
        if (num.length == 0) return 0;

        double sum = 0;

        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0) return 0;
            sum += 1.0 / num[i];
        }

        return num.length / sum;
    }

    double getGeometricMean() {
        if (num.length == 0) return 0;

        double logSum = 0;

        for (int i = 0; i < num.length; i++) {
            if (num[i] == 0) return 0;
            logSum += Math.log(num[i]);
        }

        return Math.exp(logSum / num.length);
    }

    double getMedian() {
        if (num.length == 0) return 0;

        sorting();

        int middle = num.length / 2;

        if (num.length % 2 == 1) {
            return num[middle];
        } else {
            return (num[middle - 1] + num[middle]) / 2.0;
        }
    }

    void sorting() {
        for (int i = 0; i < num.length - 1; i++) {
            for (int j = 0; j < num.length - 1 - i; j++) {
                if (num[j] > num[j + 1]) {
                    int temp = num[j];
                    num[j] = num[j + 1];
                    num[j + 1] = temp;
                }
            }
        }
    }

    void drawHistogram(int start, int end, int binCount, int scale) {
        if (binCount <= 0 || end <= start || scale <= 0) return;

        int binWidth = (end - start) / binCount;

        if (binWidth <= 0 || (end - start) % binCount != 0) return;

        for (int i = 0; i < binCount; i++) {
            int lower = start + i * binWidth;
            int upper = lower + binWidth;
            int frequency = 0;

            for (int j = 0; j < num.length; j++) {
                if (num[j] >= lower && num[j] < upper) {
                    frequency++;
                }
            }

            System.out.printf("%3d~%3d : ", lower, upper - 1);

            for (int j = 0; j < frequency / scale; j++) {
                System.out.print("#");
            }

            System.out.println(" (" + frequency + ")");
        }
    }

    void display() {
        System.out.printf("%3d :", num.length);

        for (int i = 0; i < num.length; i++) {
            System.out.printf("%3d ", num[i]);
        }

        System.out.println();
    }
}
```
```java
package homework;

public class NumbersTest {
    public static void main(String[] args) {
        int size = 100;
        int data[] = new int[size];

        for (int i = 0; i < size; i++) {
            data[i] = (int)(Math.random() * 100);
        }

        Numbers obj = new Numbers(data);

        obj.display();

        System.out.printf("Arithmetic Mean : %5.2f\n",
                obj.getArithmaticMean());

        System.out.printf("Geometric Mean : %5.2f\n",
                obj.getGeometricMean());

        System.out.printf("Harmonic Mean : %5.2f\n",
                obj.getHarmonicMean());

        System.out.printf("Median : %5.2f\n",
                obj.getMedian());

        System.out.println("\nHistogram:");

        obj.drawHistogram(0, 100, 10, 1);
    }
}
```
![Alt homework14](./img/homework14.png)

### Homework15
```java
import java.util.ArrayList;
import java.util.List;

public class C2048 {
	int[][] value = new int[4][4];
	int score = 0;
	boolean won = false;

	public C2048() {
		init();
	}

	public void init() {
		value = new int[4][4];
		score = 0;
		won = false;
		update();
		update();
	}

	public void update() {
		List<int[]> emptyCells = new ArrayList<>();

		for (int i = 0; i < 4; i++) {
			for (int j = 0; j < 4; j++) {
				if (value[i][j] == 0) {
					emptyCells.add(new int[]{i, j});
				}
			}
		}

		if (!emptyCells.isEmpty()) {
			int[] pos = emptyCells.get((int) (Math.random() * emptyCells.size()));
			value[pos[0]][pos[1]] = (Math.random() < 0.9) ? 2 : 4;
		}
	}

	private int[] mergeLine(int[] line) {
		int[] temp = new int[4];
		int idx = 0;

		for (int num : line) {
			if (num != 0) {
				temp[idx++] = num;
			}
		}

		for (int i = 0; i < 3; i++) {
			if (temp[i] != 0 && temp[i] == temp[i + 1]) {
				temp[i] *= 2;
				score += temp[i];
				if (temp[i] == 2048) {
					won = true;
				}
				temp[i + 1] = 0;
			}
		}

		int[] result = new int[4];
		idx = 0;
		for (int num : temp) {
			if (num != 0) {
				result[idx++] = num;
			}
		}
		return result;
	}

	public boolean left() {
		boolean moved = false;
		for (int i = 0; i < 4; i++) {
			int[] merged = mergeLine(value[i]);
			for (int j = 0; j < 4; j++) {
				if (value[i][j] != merged[j]) {
					moved = true;
				}
				value[i][j] = merged[j];
			}
		}
		if (moved) {
			update();
		}
		return moved;
	}

	public boolean right() {
		boolean moved = false;
		for (int i = 0; i < 4; i++) {
			int[] reversed = {value[i][3], value[i][2], value[i][1], value[i][0]};
			int[] merged = mergeLine(reversed);
			for (int j = 0; j < 4; j++) {
				int newVal = merged[3 - j];
				if (value[i][j] != newVal) {
					moved = true;
				}
				value[i][j] = newVal;
			}
		}
		if (moved) {
			update();
		}
		return moved;
	}

	public boolean up() {
		boolean moved = false;
		for (int j = 0; j < 4; j++) {
			int[] col = {value[0][j], value[1][j], value[2][j], value[3][j]};
			int[] merged = mergeLine(col);
			for (int i = 0; i < 4; i++) {
				if (value[i][j] != merged[i]) {
					moved = true;
				}
				value[i][j] = merged[i];
			}
		}
		if (moved) {
			update();
		}
		return moved;
	}

	public boolean down() {
		boolean moved = false;
		for (int j = 0; j < 4; j++) {
			int[] col = {value[3][j], value[2][j], value[1][j], value[0][j]};
			int[] merged = mergeLine(col);
			for (int i = 0; i < 4; i++) {
				int newVal = merged[3 - i];
				if (value[i][j] != newVal) {
					moved = true;
				}
				value[i][j] = newVal;
			}
		}
		if (moved) {
			update();
		}
		return moved;
	}

	public boolean isGameOver() {
		for (int i = 0; i < 4; i++) {
			for (int j = 0; j < 4; j++) {
				if (value[i][j] == 0) return false;
				if (j < 3 && value[i][j] == value[i][j + 1]) return false;
				if (i < 3 && value[i][j] == value[i + 1][j]) return false;
			}
		}
		return true;
	}
}

import javax.swing.*;
import java.awt.*;
import java.awt.event.KeyAdapter;
import java.awt.event.KeyEvent;

public class C2048GUI extends JFrame {
	private C2048 game;
	private JLabel[][] tiles = new JLabel[4][4];
	private JLabel scoreLabel;
	private boolean alreadyShownWin = false;

	public C2048GUI() {
		game = new C2048();

		setTitle("2048 게임");
		setSize(420, 500);
		setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
		setLocationRelativeTo(null);
		setResizable(false);
		setLayout(new BorderLayout(10, 10));
		getContentPane().setBackground(new Color(250, 248, 239));

		JPanel topPanel = new JPanel(new BorderLayout());
		topPanel.setBackground(new Color(250, 248, 239));
		topPanel.setBorder(BorderFactory.createEmptyBorder(15, 20, 5, 20));

		scoreLabel = new JLabel("점수: 0");
		scoreLabel.setFont(new Font("맑은 고딕", Font.BOLD, 22));
		scoreLabel.setForeground(new Color(119, 110, 101));

		JButton restartButton = new JButton("새 게임");
		restartButton.setFont(new Font("맑은 고딕", Font.BOLD, 15));
		restartButton.setBackground(new Color(143, 122, 102));
		restartButton.setForeground(Color.WHITE);
		restartButton.setFocusPainted(false);
		restartButton.setFocusable(false);
		restartButton.addActionListener(e -> {
			game.init();
			alreadyShownWin = false;
			refreshBoard();
		});

		topPanel.add(scoreLabel, BorderLayout.WEST);
		topPanel.add(restartButton, BorderLayout.EAST);
		add(topPanel, BorderLayout.NORTH);

		JPanel boardPanel = new JPanel(new GridLayout(4, 4, 10, 10));
		boardPanel.setBackground(new Color(187, 173, 160));
		boardPanel.setBorder(BorderFactory.createEmptyBorder(10, 10, 10, 10));

		JPanel boardWrapper = new JPanel(new BorderLayout());
		boardWrapper.setBackground(new Color(250, 248, 239));
		boardWrapper.setBorder(BorderFactory.createEmptyBorder(5, 20, 20, 20));
		boardWrapper.add(boardPanel, BorderLayout.CENTER);

		for (int i = 0; i < 4; i++) {
			for (int j = 0; j < 4; j++) {
				tiles[i][j] = new JLabel("", SwingConstants.CENTER);
				tiles[i][j].setOpaque(true);
				tiles[i][j].setFont(new Font("Arial", Font.BOLD, 32));
				boardPanel.add(tiles[i][j]);
			}
		}
		add(boardWrapper, BorderLayout.CENTER);

		addKeyListener(new KeyAdapter() {
			@Override
			public void keyPressed(KeyEvent e) {
				boolean moved = false;
				switch (e.getKeyCode()) {
					case KeyEvent.VK_LEFT:
					case KeyEvent.VK_A:
						moved = game.left();
						break;
					case KeyEvent.VK_RIGHT:
					case KeyEvent.VK_D:
						moved = game.right();
						break;
					case KeyEvent.VK_UP:
					case KeyEvent.VK_W:
						moved = game.up();
						break;
					case KeyEvent.VK_DOWN:
					case KeyEvent.VK_S:
						moved = game.down();
						break;
				}

				if (moved) {
					refreshBoard();
					checkGameStatus();
				}
			}
		});

		setFocusable(true);
		refreshBoard();
		setVisible(true);
	}

	private void refreshBoard() {
		scoreLabel.setText("점수: " + game.score);

		for (int i = 0; i < 4; i++) {
			for (int j = 0; j < 4; j++) {
				int val = game.value[i][j];
				tiles[i][j].setText(val == 0 ? "" : String.valueOf(val));
				tiles[i][j].setBackground(getTileColor(val));
				tiles[i][j].setForeground(val <= 4 ? new Color(119, 110, 101) : Color.WHITE);

				if (val >= 1000) {
					tiles[i][j].setFont(new Font("Arial", Font.BOLD, 24));
				} else {
					tiles[i][j].setFont(new Font("Arial", Font.BOLD, 32));
				}
			}
		}
	}

	private void checkGameStatus() {
		if (game.won && !alreadyShownWin) {
			alreadyShownWin = true;
			JOptionPane.showMessageDialog(this, "축하합니다! 2048을 달성했습니다!\n계속 플레이할 수도 있습니다.", "2048 달성!", JOptionPane.INFORMATION_MESSAGE);
		}

		if (game.isGameOver()) {
			int choice = JOptionPane.showConfirmDialog(
					this,
					"더 이상 움직일 수 없습니다.\n최종 점수: " + game.score + "\n새 게임을 시작할까요?",
					"게임 오버",
					JOptionPane.YES_NO_OPTION
			);
			if (choice == JOptionPane.YES_OPTION) {
				game.init();
				alreadyShownWin = false;
				refreshBoard();
			}
		}
	}

	private Color getTileColor(int val) {
		switch (val) {
			case 0:    return new Color(205, 193, 180);
			case 2:    return new Color(238, 228, 218);
			case 4:    return new Color(237, 224, 200);
			case 8:    return new Color(242, 177, 121);
			case 16:   return new Color(245, 149, 99);
			case 32:   return new Color(246, 124, 95);
			case 64:   return new Color(246, 94, 59);
			case 128:  return new Color(237, 207, 114);
			case 256:  return new Color(237, 204, 97);
			case 512:  return new Color(237, 200, 80);
			case 1024: return new Color(237, 197, 63);
			case 2048: return new Color(237, 194, 46);
			default:   return new Color(60, 58, 50);
		}
	}

	public static void main(String[] args) {
		SwingUtilities.invokeLater(C2048GUI::new);
	}
}
```
![Alt homework15](./img/homework15.png)
