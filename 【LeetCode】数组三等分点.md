**题目描述：**<br />
`给定一个数组nums，请找到两个三等分的点，使被分成的三个连续子数组数值之和相等（和值不包含选中的两个点）。
若可以实现，请输出由着两个三等分点下标组成的升序数组；否则，请返回空数组。`


**实现代码如下：**
```
public class DivThree {
    public int[] divThree(int[] nums) {
        int sum = Arrays.stream(nums).sum();

        int maxDivValue = sum / 3;
        int sum1st = nums[0];
        int lastJ = 0;
        int lastSum2st = 0;
        for (int i = 1; i < nums.length-3; i++) {
            int sum2st = lastSum2st;
            for (int j=Math.max(i+1, lastJ); j < nums.length-1; j++) {
                sum2st += nums[j];
                if (sum2st == sum1st) {
                    int sum3st = sum - sum1st - sum2st - nums[i] - nums[j+1];
                    if (sum3st == sum1st) {
                        return new int[] {i, j+1};
                    }
                    break;
                }
                if (sum2st > sum1st) {
                    lastJ = j;
                    lastSum2st = j == (i + 1) ? sum2st - nums[j] : sum2st - nums[j] - nums[i+1];
                    break;
                }
            }
            sum1st += nums[i];
            if (sum1st > maxDivValue) {
                break;
            }
        }

        return new int[0];
    }

    public int[] divThree1(int[] nums) {
        int sum = Arrays.stream(nums).sum();

        int maxDivValue = sum / 3;
        int sum1st = nums[0];
        for (int i = 1; i < nums.length-3; i++) {
            // TODO: sum2st的上一轮结果可以优化利用到次轮；不需要每次都从i+1尝试，从上一次终止的位置继续试探即可
            int sum2st = 0;
            for (int j = i+1; j < nums.length-1; j++) {
                sum2st += nums[j];
                if (sum2st == sum1st) {
                    int sum3st = sum - sum1st - sum2st - nums[i] - nums[j+1];
                    if (sum3st == sum1st) {
                        return new int[] {i, j+1};
                    }
                    break;
                }
                if (sum2st > sum1st) {
                    break;
                }
            }
            sum1st += nums[i];
            if (sum1st > maxDivValue) {
                break;
            }
        }

        return new int[0];
    }

    public void show(int[] nums) {
        System.out.println("**********");
        ArrayUtils.show(nums);
        ArrayUtils.show(divThree(nums));
        ArrayUtils.show(divThree1(nums));
    }
    public static void main(String[] args) {
        DivThree obj = new DivThree();
        obj.show(new int[] {1,3,4,2,2,2,1,1,2});
        obj.show(new int[] {1,1,1,1,1,1});
        obj.show(new int[] {1,1,1,1,1,1,1,1});
        obj.show(new int[] {1,3,1,2,1,1,4,4});
        obj.show(new int[] {1,3,1,4,4,4});
        obj.show(new int[] {1,2,2,1,1,1,1,2,1,1,1,1,3,2});
    }
```

