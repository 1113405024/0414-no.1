public class Score {
    public static void main(String[] args) {
        int[] scores = {70, 80, 90}; 
        int sum = 0;
        for (int score : scores) {
            sum += score;
        }
        double average = (double) sum / scores.length;
        System.out.println("總分: " + sum);
        System.out.println("平均分數: " + average);
    }
}
