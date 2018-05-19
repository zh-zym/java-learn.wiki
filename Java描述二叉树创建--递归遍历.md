###二叉树java创建 遍历
    /**
     * @Author: zhang yuan ming
     * @Date: create in 上午1:51 2018/5/19
     * @mail: zh878998515@gmail.com
     * @Description:二叉树创建  递归遍历
     */
     
    public class Tree {
        public static TreeClass createTree(int []queen){
            List<TreeClass> list = new ArrayList<>();
            TreeClass treeClass = null;
            int index = 0;
           if (queen.length>0){
                for(int i = 0;i < queen.length;i++){
                    if(i== 0){
                        treeClass = new TreeClass();
                        treeClass.setData(queen[i]);
                        list.add(treeClass);
                    }else{
                        TreeClass temp = new TreeClass();
                        temp.setData(queen[i]);
                        list.add(temp);
                        if(queen[i]%2==0){
                            list.get(index).setLeft(temp);
                        }else{
                            list.get(index).setRight(temp);
                        }
                        if (Objects.nonNull(list.get(index).getRight()) && Objects.nonNull(list.get(index).getLeft())){
                            index++;
                        }
                    }
                }
                return treeClass;
           }else{
               return null;
           }
        }
    
        public static void main(String[] args) {
            int []test = new int[]{1,2,3,4,5,6,7,8};
            TreeClass treeClass = createTree(test);
            
            System.out.println("中序遍历结果：");
            inorder(treeClass);
            System.out.println("\n先序遍历结果：");
            order(treeClass);
            System.out.println("\n后序遍历结果：");
            outorder(treeClass);
        }

        /**
         * 递归实现中序遍历二叉树
         * 左树 跟 右树
         * @param treeClass
         */
        private static void inorder(TreeClass treeClass){
            if (Objects.nonNull(treeClass)){
                inorder((TreeClass)treeClass.getLeft());
                System.out.printf(" "+ treeClass.getData());
                inorder((TreeClass)treeClass.getRight());
            }
        }
    
        /**
         * 递归实现先序遍历
         * 先跟 后左树  右树
         */
        private static void order(TreeClass treeClass){
            if (Objects.nonNull(treeClass)){
                System.out.printf(" "+ treeClass.getData());
                order((TreeClass)treeClass.getLeft());
                order((TreeClass)treeClass.getRight());
            }
        }
        /**
         * 后序遍历
         * 最后输出跟节点 先左，后右 然后中
         */
         private static void outorder(TreeClass treeClass){
             if (Objects.nonNull(treeClass)){
                 outorder((TreeClass)treeClass.getLeft());
                 outorder((TreeClass)treeClass.getRight());
                 System.out.printf(" "+ treeClass.getData());
             }
         }
    
    
         static class TreeClass{
                    private int data;
                    private Object left;
                    private Object right;
            
                    public TreeClass() {
                    }
            
                    public int getData() {
                        return data;
                    }
            
                    public void setData(int data) {
                        this.data = data;
                    }
            
                    public Object getLeft() {
                        return left;
                    }
            
                    public void setLeft(Object left) {
                        this.left = left;
                    }
            
                    public Object getRight() {
                        return right;
                    }
            
                    public void setRight(Object right) {
                        this.right = right;
                    }
                }
    }