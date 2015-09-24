It's a good idea to diagram out the flow of the interview process before you begin.

In the diagram above, the questions q2, q3, q4, and q5 will be the outer loop, and q6 and q7 will be an inner loop.

In order for LogicPull to keep track correctly of all variables inside the loop, you must name the outer loop and inner loop differently.

Before entering a loop, you must initialize a loop counter variable. In q1, we assign a variable `outer_loop` to 0 and `inner_loop` to 0. The inner_loop variable needs to be initalized outside any loops, and will be reset to 0 before each iteration of the inner loop.

When referencing variables inside a looped question (a name has been given), you must use the loop counter variable (outer_loop) that was set. For example, let's say we are in question q2 and need to assign some logic based.

The outer loop needs to track how many times the inner loop ran. The reason for this because LogicPull stores all answers from a loop in a single array, so if we are visiting the inner loop multiple teams we need a way to know which portion of the array corresponds with the outer loop iteration. We use a inner_loop_tracker variable to store this data. **It is important that this varibale is declared inside the outer loop.**

Assign a variable for the inner loop counter, and a counter variable to keep track of the total number of times the inner loop has run. An inner loop stores all answers in a single array so you will need to store the total loop run count to figure out which inner loop corresponds to the parent loop. Before each inner loop iteraton, the inner_loop couner needs to be reset.

The reason the condition uses the outer loop counter is because this question could appear multiple times and you need to make sure you are referencing the correct loop iteration 


For each iteration of the inner loop, not only do we need to increment the inner_loop variable, but also the total_inner_count variable.

## Stylsheet

```xml
<?xml version="1.0"?>
<fo:root xmlns:fo="http://www.w3.org/1999/XSL/Format">
  <fo:layout-master-set>
    <fo:simple-page-master master-name="Out" page-width="8.5in" page-height="11in" margin-top="1in" margin-bottom="0.5in" margin-left="0.75in" margin-right="0.75in">
      <fo:region-body margin-top="1in" margin-bottom="0.25in"/>
      <fo:region-before extent="1in"/>
      <fo:region-after extent="0.25in"/>
      <fo:region-start extent="0in"/>
      <fo:region-end extent="0in"/>
    </fo:simple-page-master>
  </fo:layout-master-set>
  <fo:page-sequence master-reference="Out" initial-page-number="1" force-page-count="no-force">
        <fo:static-content flow-name="xsl-region-before">
      <fo:block font-size="14pt" text-align="center">Sample for Nested Looping</fo:block>
      <fo:block font-size="13pt" font-weight="bold" text-align="center"><%= dateFormat() %></fo:block>
        </fo:static-content>

    <fo:flow flow-name="xsl-region-body" font-size="10pt">

      <fo:block line-height="5pt"><fo:leader /></fo:block>
      
      <fo:block><fo:inline font-weight="bold" font-size="11pt">Collected Data</fo:inline></fo:block>

      <fo:block><fo:leader /></fo:block>

      <fo:block><fo:inline font-style="italic">In the interest of simplicity, not all information collected from the demo intervew has been output to this form. The point of interest is the nested looping which displays all data efficiently and in an organized manner.</fo:inline></fo:block>

      <fo:block><fo:leader /></fo:block>


      <!--

        Main Loop

        The outer loop is the first for loop. We intialize two couters (i, k) to be used 
        


      -->
      <% for (var i = 0, k = 0; i <= master['outer_loop'].getAnswer(); i+=1) { %>

        <fo:block font-size="11pt">
          <fo:inline font-weight="bold" text-decoration="underline">Outer Loop Iteration <%= i %> </fo:inline>
        </fo:block>

        <fo:block><fo:leader /></fo:block>

        <fo:block start-indent="15pt" padding-left="10pt" margin-left="10pt">
          <fo:inline font-weight="bold">Outer Loop Data:</fo:inline>
          <fo:inline><%= master['q2_0'].getAnswer()[i] %></fo:inline>
        </fo:block>

        <fo:block><fo:leader /></fo:block>

        <!-- 

          Go through the inner loop. The inner_loop_tracker variable we set is used here to find out how many times the inner loop ran.
          The counter we initialized in the first loop (k) is incremented each iteration so it points to the correct value in the 
          inner loop.

        -->
        <% for (var j = 0; j <= master['inner_loop_tracker'].getAnswer()[i]; j+=1, k+=1) { %>
          <fo:block start-indent="35pt" padding-left="20pt" margin-left="20pt">
            <fo:inline font-style="italic" text-decoration="underline">Inner Loop Iteration <%= j %></fo:inline>
          </fo:block>

          <fo:block start-indent="55pt" padding-left="30pt" margin-left="30pt">
            <fo:inline font-weight="bold">Inner Loop Data:</fo:inline>
            <fo:inline><%= master['q6_0'].getAnswer()[k] %></fo:inline>
          </fo:block>

          <fo:block><fo:leader /></fo:block>
        <% } %> <!-- inner loop for -->

        <fo:block><fo:leader /></fo:block>
      <% } %> <!-- outer loop for -->


    </fo:flow>
  </fo:page-sequence>
</fo:root>

```