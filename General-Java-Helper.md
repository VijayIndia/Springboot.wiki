1.Reading Data from resource folder 

`            BufferedReader br = new BufferedReader(new FileReader("src//main//resources//powerball.json"));`<br>
            `String tempStr="",str="";`<br>
            `while((tempStr=br.readLine())!=null){`<br>
                `str = str.concat(tempStr.trim());`<br>
            `}`<br>