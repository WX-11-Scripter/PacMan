import javax.swing.*;
import java.awt.*;
import java.awt.event.*;

public class PacManGame extends JPanel implements ActionListener, KeyListener {

    private int pacmanX = 100;
    private int pacmanY = 100;
    private int pacmanSize = 30;
    private int pacmanSpeed = 5;

    private int dotX = 200;
    private int dotY = 200;
    private int dotSize = 10;

    private int score = 0;

    private Timer timer;

    public PacManGame() {
        setBackground(Color.BLACK);
        setFocusable(true);
        addKeyListener(this);
        timer = new Timer(16, this); // 60 FPS
        timer.start();
    }

    @Override
    protected void paintComponent(Graphics g) {
        super.paintComponent(g);

        // Pac-Man (gelb)
        g.setColor(Color.YELLOW);
        g.fillOval(pacmanX, pacmanY, pacmanSize, pacmanSize);

        // Punkt (weiß)
        g.setColor(Color.WHITE);
        g.fillOval(dotX, dotY, dotSize, dotSize);

        // Punkteanzeige
        g.setColor(Color.GREEN);
        g.setFont(new Font("Arial", Font.BOLD, 18));
        g.drawString("Punkte: " + score, 10, 20);
    }

    @Override
    public void actionPerformed(ActionEvent e) {
        // Kollision prüfen
        if (Math.abs(pacmanX - dotX) < pacmanSize && Math.abs(pacmanY - dotY) < pacmanSize) {
            score++;
            dotX = (int) (Math.random() * (getWidth() - dotSize));
            dotY = (int) (Math.random() * (getHeight() - dotSize));
        }

        repaint();
    }

    // Tasteneingaben
    @Override
    public void keyPressed(KeyEvent e) {
        int key = e.getKeyCode();

        if (key == KeyEvent.VK_LEFT) pacmanX -= pacmanSpeed;
        if (key == KeyEvent.VK_RIGHT) pacmanX += pacmanSpeed;
        if (key == KeyEvent.VK_UP) pacmanY -= pacmanSpeed;
        if (key == KeyEvent.VK_DOWN) pacmanY += pacmanSpeed;
    }

    @Override public void keyReleased(KeyEvent e) {}
    @Override public void keyTyped(KeyEvent e) {}

    // Main-Methode
    public static void main(String[] args) {
        JFrame frame = new JFrame("Pac-Man in Java");
        PacManGame game = new PacManGame();

        frame.add(game);
        frame.setSize(500, 500);
        frame.setDefaultCloseOperation(JFrame.EXIT_ON_CLOSE);
        frame.setLocationRelativeTo(null); // zentriert
        frame.setVisible(true);
    }
}
