# Ai-based-recipe-generator-
import React, { useEffect, useState } from "react";

const API_BASE_URL = "http://localhost:5000/api";

// =================== API HELPER ===================
async function apiRequest(path, method = "GET", body = null, token = null) {
  const headers = {
    "Content-Type": "application/json",
  };
  if (token) {
    headers["Authorization"] = `Bearer ${token}`;
  }

  const res = await fetch(`${API_BASE_URL}${path}`, {
    method,
    headers,
    body: body ? JSON.stringify(body) : null,
  });

  let data = {};
  try {
    data = await res.json();
  } catch (e) {
    // ignore
  }

  if (!res.ok) {
    throw new Error(data.message || "Request failed");
  }

  return data;
}

// =================== COMMON COMPONENTS ===================
function BackButton({ onBack }) {
  return (
    <button
      className="btn secondary-btn"
      onClick={onBack}
      style={{ marginBottom: "15px" }}
    >
      ← Back
    </button>
  );
}

// Recipe card used everywhere
function RecipeCard({ recipe, onSave, onFavorite, onRemove }) {
  return (
    <div className="card recipe-card">
      <h3>{recipe.title}</h3>

      <p className="label">Ingredients:</p>
      <p className="mono-text">{recipe.ingredients_text}</p>

      <p className="label">Instructions:</p>
      <pre className="instructions">{recipe.instructions}</pre>

      <div className="recipe-actions">
        {onSave && (
          <button
            className="btn secondary-btn"
            onClick={() => onSave(recipe.id)}
          >
            Save Recipe
          </button>
        )}
        {onFavorite && (
          <button
            className="btn primary-btn"
            onClick={() => onFavorite(recipe.id)}
          >
            Add to Favourite
          </button>
        )}
        {onRemove && (
          <button className="btn danger-btn" onClick={() => onRemove(recipe.id)}>
            Remove
          </button>
        )}
      </div>
    </div>
  );
}

// =================== AUTH PAGE ===================
function AuthPage({ onAuthSuccess }) {
  const [isSignup, setIsSignup] = useState(true);
  const [fullName, setFullName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [message, setMessage] = useState("");

  const handleSubmit = async (event) => {
    event.preventDefault();
    setMessage("");

    try {
      if (isSignup) {
        const data = await apiRequest("/signup", "POST", {
          full_name: fullName,
          email,
          password,
        });
        onAuthSuccess(data.token, { full_name: data.user.full_name, email });
      } else {
        const data = await apiRequest("/login", "POST", {
          email,
          password,
        });
        onAuthSuccess(data.token, { full_name: data.user.full_name, email });
      }
    } catch (error) {
      setMessage(error.message);
    }
  };

  return (
    <div className="card auth-card">
      <h2>{isSignup ? "Sign Up" : "Login"}</h2>
      <form onSubmit={handleSubmit} className="form">
        {isSignup && (
          <div className="form-group">
            <label>Full Name</label>
            <input
              type="text"
              value={fullName}
              onChange={(e) => setFullName(e.target.value)}
              placeholder="Enter your name"
              required
            />
          </div>
        )}
        <div className="form-group">
          <label>Email</label>
          <input
            type="email"
            value={email}
            onChange={(e) => setEmail(e.target.value)}
            placeholder="you@example.com"
            required
          />
        </div>
        <div className="form-group">
          <label>Password</label>
          <input
            type="password"
            value={password}
            onChange={(e) => setPassword(e.target.value)}
            placeholder="Enter password"
            required
          />
        </div>
        {message && <p className="error-text">{message}</p>}
        <button type="submit" className="btn primary-btn">
          {isSignup ? "Create Account" : "Login"}
        </button>
      </form>
      <p className="toggle-text">
        {isSignup ? "Already have an account?" : "New here?"}{" "}
        <button
          type="button"
          className="link-button"
          onClick={() => setIsSignup(!isSignup)}
        >
          {isSignup ? "Login" : "Sign Up"}
        </button>
      </p>
    </div>
  );
}

// =================== DASHBOARD ===================
function Dashboard({ user, onNavigate, onLogout }) {
  return (
    <div className="card dashboard-card">
      <h2>Welcome, {user.full_name}</h2>
      <p>Select an option:</p>
      <div className="button-grid">
        <button
          className="btn primary-btn"
          onClick={() => onNavigate("addIngredients")}
        >
          Add Ingredients
        </button>
        <button
          className="btn secondary-btn"
          onClick={() => onNavigate("saved")}
        >
          View Saved Recipes
        </button>
        <button
          className="btn secondary-btn"
          onClick={() => onNavigate("favorites")}
        >
          Favourite Recipes
        </button>
        <button className="btn danger-btn" onClick={onLogout}>
          Logout
        </button>
      </div>
    </div>
  );
}

// =================== ADD INGREDIENTS PAGE ===================
function AddIngredientsPage({ token, onBack }) {
  const [commonIngredients, setCommonIngredients] = useState([]);
  const [selectedIngredients, setSelectedIngredients] = useState([]);
  const [extraIngredient, setExtraIngredient] = useState("");
  const [recipes, setRecipes] = useState([]);
  const [message, setMessage] = useState("");

  useEffect(() => {
    const loadCommon = async () => {
      try {
        const data = await apiRequest("/ingredients/common", "GET", null, token);
        setCommonIngredients(data.ingredients || []);
      } catch (error) {
        setMessage(error.message);
      }
    };
    loadCommon();
  }, [token]);

  const toggleIngredient = (item) => {
    setSelectedIngredients((prev) =>
      prev.includes(item)
        ? prev.filter((ing) => ing !== item)
        : [...prev, item]
    );
  };

  const handleAddExtra = () => {
    const trimmed = extraIngredient.trim();
    if (trimmed && !selectedIngredients.includes(trimmed)) {
      setSelectedIngredients((prev) => [...prev, trimmed]);
    }
    setExtraIngredient("");
  };

  const handleGenerate = async () => {
    setMessage("");
    setRecipes([]);
    if (selectedIngredients.length === 0) {
      setMessage("Please select or add at least one ingredient");
      return;
    }
    try {
      const data = await apiRequest(
        "/recipes/generate",
        "POST",
        { ingredients: selectedIngredients },
        token
      );
      setRecipes(data.recipes || []);
    } catch (error) {
      setMessage(error.message);
    }
  };

  const handleSaveRecipe = async (recipeId) => {
    try {
      const data = await apiRequest(
        "/recipes/save",
        "POST",
        { recipe_id: recipeId },
        token
      );
      alert(data.message);
    } catch (error) {
      alert(error.message);
    }
  };

  const handleFavoriteRecipe = async (recipeId) => {
    try {
      const data = await apiRequest(
        "/recipes/favorite",
        "POST",
        { recipe_id: recipeId },
        token
      );
      alert(data.message);
    } catch (error) {
      alert(error.message);
    }
  };

  return (
    <div className="page">
      <BackButton onBack={onBack} />
      <h2>Add Ingredients</h2>
      <div className="card">
        <h3>Common Ingredients</h3>
        <div className="chips-container">
          {commonIngredients.map((ing) => (
            <button
              key={ing}
              type="button"
              className={
                selectedIngredients.includes(ing)
                  ? "chip chip-selected"
                  : "chip"
              }
              onClick={() => toggleIngredient(ing)}
            >
              {ing}
            </button>
          ))}
        </div>

        <div className="form-group inline-group">
          <input
            type="text"
            value={extraIngredient}
            onChange={(e) => setExtraIngredient(e.target.value)}
            placeholder="Add extra ingredient (e.g., Coriander)"
          />
          <button
            type="button"
            className="btn secondary-btn"
            onClick={handleAddExtra}
          >
            Add
          </button>
        </div>

        <div className="selected-ingredients">
          <p className="label">Selected Ingredients:</p>
          {selectedIngredients.length === 0 ? (
            <p className="muted">No ingredients selected yet.</p>
          ) : (
            <p className="mono-text">{selectedIngredients.join(", ")}</p>
          )}
        </div>

        <button className="btn primary-btn" onClick={handleGenerate}>
          Generate Recipe
        </button>
        {message && <p className="error-text">{message}</p>}
      </div>

      {recipes.length > 0 && (
        <div className="recipes-list">
          <h2>Generated Recipes</h2>
          {recipes.map((recipe) => (
            <RecipeCard
              key={recipe.id}
              recipe={recipe}
              onSave={handleSaveRecipe}
              onFavorite={handleFavoriteRecipe}
            />
          ))}
        </div>
      )}
    </div>
  );
}

// =================== SAVED RECIPES PAGE ===================
function SavedRecipesPage({ token, onBack }) {
  const [recipes, setRecipes] = useState([]);
  const [message, setMessage] = useState("");

  useEffect(() => {
    const loadSaved = async () => {
      setMessage("");
      try {
        const data = await apiRequest("/recipes/saved", "GET", null, token);
        setRecipes(data.recipes || []);
      } catch (error) {
        setMessage(error.message);
      }
    };
    loadSaved();
  }, [token]);

  const handleRemove = async (id) => {
    try {
      const data = await apiRequest(
        "/recipes/saved/remove",
        "POST",
        { recipe_id: id },
        token
      );
      alert(data.message);
      setRecipes((prev) => prev.filter((r) => r.id !== id));
    } catch (error) {
      alert(error.message);
    }
  };

  return (
    <div className="page">
      <BackButton onBack={onBack} />
      <h2>Saved Recipes</h2>
      {message && <p className="error-text">{message}</p>}
      {recipes.length === 0 ? (
        <p className="muted">No saved recipes yet.</p>
      ) : (
        <div className="recipes-list">
          {recipes.map((recipe) => (
            <RecipeCard
              key={recipe.id}
              recipe={recipe}
              onRemove={handleRemove}
            />
          ))}
        </div>
      )}
    </div>
  );
}

// =================== FAVOURITE RECIPES PAGE ===================
function FavoriteRecipesPage({ token, onBack }) {
  const [recipes, setRecipes] = useState([]);
  const [message, setMessage] = useState("");

  useEffect(() => {
    const loadFav = async () => {
      setMessage("");
      try {
        const data = await apiRequest(
          "/recipes/favorites",
          "GET",
          null,
          token
        );
        setRecipes(data.recipes || []);
      } catch (error) {
        setMessage(error.message);
      }
    };
    loadFav();
  }, [token]);

  const handleRemove = async (id) => {
    try {
      const data = await apiRequest(
        "/recipes/favorites/remove",
        "POST",
        { recipe_id: id },
        token
      );
      alert(data.message);
      setRecipes((prev) => prev.filter((r) => r.id !== id));
    } catch (error) {
      alert(error.message);
    }
  };

  return (
    <div className="page">
      <BackButton onBack={onBack} />
      <h2>Favourite Recipes</h2>
      {message && <p className="error-text">{message}</p>}
      {recipes.length === 0 ? (
        <p className="muted">No favourite recipes yet.</p>
      ) : (
        <div className="recipes-list">
          {recipes.map((recipe) => (
            <RecipeCard
              key={recipe.id}
              recipe={recipe}
              onRemove={handleRemove}
            />
          ))}
        </div>
      )}
    </div>
  );
}

// =================== MAIN APP ===================
function App() {
  const [token, setToken] = useState(null);
  const [currentUser, setCurrentUser] = useState(null);
  const [page, setPage] = useState("auth");

  useEffect(() => {
    const storedToken = localStorage.getItem("authToken");
    const storedUser = localStorage.getItem("authUser");
    if (storedToken && storedUser) {
      setToken(storedToken);
      setCurrentUser(JSON.parse(storedUser));
      setPage("dashboard");
    }
  }, []);

  const handleAuthSuccess = (newToken, user) => {
    setToken(newToken);
    setCurrentUser(user);
    localStorage.setItem("authToken", newToken);
    localStorage.setItem("authUser", JSON.stringify(user));
    setPage("dashboard");
  };

  const handleLogout = () => {
    setToken(null);
    setCurrentUser(null);
    localStorage.removeItem("authToken");
    localStorage.removeItem("authUser");
    setPage("auth");
  };

  const renderContent = () => {
    if (!token || !currentUser || page === "auth") {
      return <AuthPage onAuthSuccess={handleAuthSuccess} />;
    }

    if (page === "dashboard") {
      return (
        <Dashboard
          user={currentUser}
          onNavigate={setPage}
          onLogout={handleLogout}
        />
      );
    }

    if (page === "addIngredients") {
      return (
        <AddIngredientsPage
          token={token}
          onBack={() => setPage("dashboard")}
        />
      );
    }

    if (page === "saved") {
      return (
        <SavedRecipesPage
          token={token}
          onBack={() => setPage("dashboard")}
        />
      );
    }

    if (page === "favorites") {
      return (
        <FavoriteRecipesPage
          token={token}
          onBack={() => setPage("dashboard")}
        />
      );
    }

    return null;
  };

  return (
    <div className="app-container">
      <header className="app-header">
        <h1>AI-Based Recipe Generator from Available Ingredients</h1>
        {token && currentUser && (
          <div className="header-user">
            <span>{currentUser.full_name}</span>
          </div>
        )}
      </header>
      <main className="app-main">{renderContent()}</main>
    </div>
  );
}

export default App;