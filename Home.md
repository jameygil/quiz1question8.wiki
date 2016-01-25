module Blog (title, body)
class Article
class Snippet << Article
  def title
    return Snippet
  end
  def body
    return "b" *100 + "..."
  end
