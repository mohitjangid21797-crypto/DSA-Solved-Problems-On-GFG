## 01. DFS of Graph

The problem can be found at the following link: [Question Link](https://www.geeksforgeeks.org/problems/depth-first-traversal-for-a-graph/1)

### Problem Description

**Task:** Given a connected undirected graph containing V vertices represented by a 2-d adjacency list adj[][], where each adj[i] represents the list of vertices connected to vertex i. Perform a Depth First Search (DFS) traversal starting from vertex 0, visiting vertices from left to right as per the given adjacency list, and return a list containing the DFS traversal of the graph.Note: Do traverse in the same order as they are in the given adjacency list.Examples:Input: adj[][] = [[2, 3, 1], [0], [0, 4], [0], [2]]Output: [0, 2, 4, 3, 1]Explanation: Starting from 0, the DFS traversal proceeds as follows:Visit 0 → Output: 0 Visit 2 (the first neighbor of 0) → Output: 0, 2 Visit 4 (the first neighbor of 2) → Output: 0, 2, 4 Backtrack to 2, then backtrack to 0, and visit 3 → Output: 0, 2, 4, 3 Finally, backtrack to 0 and visit 1 → Final Output: 0, 2, 4, 3, 1Input: adj[][] = [[1, 2], [0, 2], [0, 1, 3, 4], [2], [2]]

#### Examples

##### Example 1

- **Output:**
```text
[0, 1, 2, 3, 4]
```
- **Explanation:** Starting from 0, the DFS traversal proceeds as follows: Visit 0 → Output: 0 Visit 1 (the first neighbor of 0) → Output: 0, 1 Visit 2 (the first neighbor of 1) → Output: 0, 1, 2 Visit 3 (the first neighbor of 2) → Output: 0, 1, 2, 3 Backtrack to 2 and visit 4 → Final Output: 0, 1, 2, 3, 4

### Time and Auxiliary Space Complexity

- **Expected Time Complexity:** O(V + E)
- **Expected Auxiliary Space Complexity:** O(V + E)

### Accepted Solutions (3)

#### Solution 1 (C++)

- **Submitted:** 2026-12-01 14:46:32
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
  void DFS(int node , vector<vector<int>>& Adj , vector<bool>&visited , vector<int>&ans)
  {
      visited[node] = 1;
      ans.push_back(node);
      for(int i = 0 ; i<Adj[node].size() ; i++)
      {
          if(!visited[Adj[node][i]])
          {
              DFS(Adj[node][i] , Adj , visited , ans);
          }
      }
  }
    vector<int> dfs(vector<vector<int>>& adj) {
        // Code here
        vector<int>ans;
        vector<bool>visited(adj.size() , 0);
        DFS(0 , adj , visited , ans);
        return ans;
    }
};
```

#### Solution 2 (C++)

- **Submitted:** 2026-11-30 22:27:42
- **Status:** Correct
- **Marks:** 0

```cpp
class Solution {
  public:
  void DFS(int node , vector<vector<int>>& Adj , vector<bool>&visited , vector<int>&ans)
  {
      visited[node] = 1;
      ans.push_back(node);
      for(int i = 0 ; i<Adj[node].size() ; i++)
      {
          if(!visited[Adj[node][i]])
          {
              DFS(Adj[node][i] , Adj , visited , ans);
          }
      }
  }
    vector<int> dfs(vector<vector<int>>& adj) {
        // Code here
        vector<int>ans;
        vector<bool>visited(adj.size() , 0);
        DFS(0 , adj , visited , ans);
        return ans;
    }
};
```

#### Solution 3 (C++)

- **Submitted:** 2026-11-30 22:27:31
- **Status:** Correct
- **Marks:** 2

```cpp
class Solution {
  public:
  void DFS(int node , vector<vector<int>>& Adj , vector<bool>&visited , vector<int>&ans)
  {
      visited[node] = 1;
      ans.push_back(node);
      for(int i = 0 ; i<Adj[node].size() ; i++)
      {
          if(!visited[Adj[node][i]])
          {
              DFS(Adj[node][i] , Adj , visited , ans);
          }
      }
  }
    vector<int> dfs(vector<vector<int>>& adj) {
        // Code here
        vector<int>ans;
        vector<bool>visited(adj.size() , 0);
        DFS(0 , adj , visited , ans);
        return ans;
    }
};
```

*Generated on: 12/1/2026, 3:01:02 PM*