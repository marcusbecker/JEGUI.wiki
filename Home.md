public class Teste {

	public static void main(String[] args) {

		int cFPS = 0;

		int fps = Math.round(1000 / 60f);

		System.out.println("FPS " + fps);

		final DateFormat df = new SimpleDateFormat("H:m:ss:SS");

		long nextUpdate = System.currentTimeMillis() + fps;

		long nextSecond = System.currentTimeMillis() + 1000;

		int delay = 0;

		Random r = new Random();

		while (true) {
			if (fps <= 0)
				break;

			long currentTime = System.currentTimeMillis();

			if (currentTime >= nextSecond) {
				System.out.println("\nFPS counter " + cFPS);
				System.out.println(df.format(currentTime));

				cFPS = 0;
				nextSecond = System.currentTimeMillis() + 1000;

				// System.out.println("\ndelay " + delay);
			}

			if (currentTime >= nextUpdate) {
				System.out.print(cFPS + " | ");

				cFPS++;

				if (delay < 10) {
					// Update, draw
					int sum = 0;
					for (int i = 0; i < 2000000; i++) {
						sum += i + i;
					}
					if (r.nextInt(5) == 5)// nunca ocorrera
						System.out.println("sum " + sum);
					// Fim update, draw

					delay += (int) (System.currentTimeMillis() - currentTime);
					nextUpdate = System.currentTimeMillis() + fps;

				} else {
					System.err.println("\tSKIP " + delay);
					nextUpdate = System.currentTimeMillis() + fps - delay;
					delay = 0;
				}
			}
		}
	}

}
