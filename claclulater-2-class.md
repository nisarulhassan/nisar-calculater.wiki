/*
 * To change this license header, choose License Headers in Project Properties.
 * To change this template file, choose Tools | Templates
 * and open the template in the editor.
 */
package assign;

import java.awt.event.ActionEvent;
import java.awt.event.ActionListener;
import javax.swing.*;


public class ass extends JFrame implements ActionListener{
    JPanel panel = new JPanel();
    JLabel label = new JLabel();
    JTextField t = new JTextField();
    JButton b1 = new JButton("1");
    JButton b2 = new JButton ("2");
      JButton b3=new JButton("3");
    JButton b4=new JButton("/");
    JButton b5=new JButton("4");
    JButton b6=new JButton("5");
    JButton b7=new JButton("6");
    JButton b8=new JButton("*");
    JButton b9=new JButton("7");
    JButton b10=new JButton("8");
    JButton b11=new JButton("9");
    JButton b12=new JButton("-");
    JButton b13=new JButton("=");
    JButton b14=new JButton(".");
    JButton b15=new JButton("0");
    JButton b16=new JButton("+");
    String value,v1,v2,operator,equalOperator,num1,num2,finalanswer,freenum1;
   double n1,n2,frenum1,ans;
    StringBuilder builder =new StringBuilder();
    
    
    
     ass(){
        value = v1=v2=operator=equalOperator=num1=num2=finalanswer=freenum1="";
        panel.setLayout(null);
        add(panel);
        panel.add(label);
        panel.add(t);
        t.setBounds(10, 10, 250, 30);
        
        panel.add(b1);
        b1.setBounds(30, 50,50, 40);
        panel.add(b2);
        b2.setBounds(90, 50, 50, 40);
           panel.add(b3);
       b3.setBounds(150, 50, 50, 40);
       panel.add(b4);
       b4.setBounds(210, 50, 50,40);
       panel.add(b5);
       b5.setBounds(30, 110, 50,40);
       panel.add(b6);
       b6.setBounds(90, 110, 50, 40);
       panel.add(b7);
       b7.setBounds(150, 110, 50, 40);
       panel.add(b8);
       b8.setBounds(210, 110, 50, 40);
       panel.add(b9);
       b9.setBounds(30, 170, 50, 40);
       panel.add(b10);
       b10.setBounds(90,170, 50, 40);
       panel.add(b11);
       b11.setBounds(150, 170, 50, 40);
       panel.add(b12);
      b12.setBounds(210,170, 50, 40);
      panel.add(b13);
      b13.setBounds(30, 230,50, 40);
      panel.add(b14);
      b14.setBounds(90, 230, 50, 40);
      panel.add(b15);
      b15.setBounds(150, 230, 50, 40);
      panel.add(b16);
      b16.setBounds(210, 230, 50, 40);
    b1.addActionListener(this);
   b2.addActionListener(this);
   b3.addActionListener(this);
   b4.addActionListener(this);
   b5.addActionListener(this);
   b6.addActionListener(this);
   b7.addActionListener(this);
   b8.addActionListener(this);
   b9.addActionListener(this);
   b10.addActionListener(this);
   b11.addActionListener(this);
   b12.addActionListener(this);
   b13.addActionListener(this);
   b14.addActionListener(this);
   b15.addActionListener(this);
   b16.addActionListener(this);
   StringBuilder builder=new StringBuilder();
  
    
    }
    void operation(){
        if(value=="+" || value=="-" || value=="*" || value=="/" || value=="=" ){
            builder.delete(0,num1.length());
            if(value=="="){
                equalOperator=value;
            }
            else{
                operator = value;
        }
          
        }
        else {
            builder.append(value);
        
        if (operator==""){
            num1 =freenum1=builder.toString();
                
                }
        else if(operator!=""){
            
           num2= builder.toString();
        }
    }
          if(equalOperator=="="){
              System.out.print("num2"+num2);
              frenum1= Double.valueOf(num1);
              
              n2= Double.valueOf(num2);
          
          if(operator=="+"){
              ans=frenum1+n2;
              System.out.println("num1 value:"+frenum1+"num2 value:"+n2);
          }
          else if(operator=="-"){
              ans=frenum1-n2;
              
          }
          else if(operator=="*"){
              ans=frenum1*n2;
          }
          else if(operator=="/"){
              ans=frenum1/n2;
          }
}
          answerview();
    }  
   
  void answerview(){
      if(operator==""){
          t.setText(num1);
      }
      else if(operator!=""){
          t.setText(num1+" "+operator+" "+num2);
      }
      if(equalOperator=="="){
          if(n2==0.0){
              finalanswer=String.valueOf(n2);
              t.setText(finalanswer);
          }
          finalanswer=String.valueOf(ans);
          t.setText(finalanswer);
      }
  }
    public void actionPerformed (ActionEvent e){
       if (e.getSource()==b1){
           value="1";
           operation();
       }
       else if(e.getSource()==b2){
           value="2";
           operation();
       }
        else if (e.getSource()==b3){
           value="3";
           operation();
       }
       else if(e.getSource()==b4){
           value="/";
           operation();
       }
       else if(e.getSource()==b5){
           value="4";
           operation();
       }
       else if(e.getSource()==b6){
           value="5";
          operation();
       }
       else if(e.getSource()==b7){
           value="6";
           operation();
           
       }
       else if (e.getSource()==b8){
           value="*";
           operation();
       }
       else if(e.getSource()==b9){
           value="7";
           operation();
           
       }
       else if (e.getSource()==b10){
           value="8";
           operation();
       }
       else if(e.getSource()==b11){
           value="9";
           operation();
           
       }
       else if(e.getSource()==b12){
           value="-";
           operation();
       }
       else if(e.getSource()==b13){
           value="=";
           operation();
       }
       else if (e.getSource()==b14){
           value=".";
           operation();
       }
       else if(e.getSource()==b15){
           value="0";
           operation();
       }
       else if (e.getSource()==b16){
       value="+";
       operation();
       
}
       
   }
}
       
    
    
