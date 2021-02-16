
Bir sistemde iç içe karışık if'lerde kurtulmak okunabilirlik açısından önemlidir, ifleri parçalayarak daha okunur hale getirilebilir. Aşağıdaki Movie classında önce smell code hali sonrasında da düzenlenmiş halini görebilirsiniz. 

```java

public class Movie {

    String rating;

    public Movie(String rating) {
        super();
        this.rating = rating;
    }

    public String getRating() {
        return rating;
    }

    /*Axx or By
    Where x represents any digit between 0 and 9, and y represents 
    any digit between 1 and 4*/
    public boolean isValidRating() {
        if (this.getRating() != null) {
            if (this.getRating().substring(0, 1).equalsIgnoreCase("B")
                    && this.getRating().length() == 2) {
                if (StringUtils.isNumeric(this.getRating().substring(1, 2))
                        && Integer.parseInt(this.getRating().substring(1, 2)) > 0
                        && Integer.parseInt(this.getRating().substring(1, 2)) < 5)
                    return true;

            } else if (this.getRating().substring(0, 1).equalsIgnoreCase("A")
                    && this.getRating().length() == 3
                    && StringUtils.isNumeric(this.getRating().substring(1, 3)))
                return true;

        }
        return false;
    }

    public void setRating(String rating) {
        this.rating = rating;
    }
}

```
Movie class'ının Refactor edilmiş hali

```java
package refactoring;

import java.util.Optional;
import org.apache.commons.lang3.StringUtils;

public class MovieRefactored {

	private String rating;
	private String firstChar;

	public MovieRefactored(String rating) {
		this.rating = rating;
	}

	public boolean isValidRating() {

		if (!Optional.ofNullable(rating).isPresent()) {
			return false;
		}

		firstChar = this.getRating().substring(0, 1);

		if (isValidBRating())
			return true;

		if (isValidARating())
			return true;

		return false;
	}

	private boolean isValidARating() {

		if (!"A".equalsIgnoreCase(firstChar)) {
			return false;
		}

		if (this.getRating().length() != 3) {
			return false;
		}

		if (!StringUtils.isNumeric(this.getRating().substring(1, 3))) {
			return false;
		}

		return true;
	}

	private boolean isValidBRating() {

		if ("B".equalsIgnoreCase(firstChar)) {
			return false;
		}

		if (this.getRating().length() != 2) {
			return false;
		}

		String secondChar = this.getRating().substring(1, 2);

		if (!StringUtils.isNumeric(secondChar)) {
			return false;
		}

		int ratingValueB = Integer.parseInt(secondChar);

		if (!(ratingValueB > 0 && ratingValueB < 5)) {
			return false;
		}

		return true;

	}

	public String getRating() {
		return rating;
	}

	public void setRating(String rating) {
		this.rating = rating;
	}

	public String getFirstChar() {
		return firstChar;
	}

	public void setFirstChar(String firstChar) {
		this.firstChar = firstChar;
	}
}
```
